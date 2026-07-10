# Design Document: AI-Powered CSV Importer

## Overview

The AI-powered CSV Importer is a full-stack application enabling GrowEasy CRM users to import lead data from CSV files with arbitrary formats. The system leverages AI language models to intelligently map CSV columns to standardized CRM fields, eliminating manual configuration and reducing data entry errors.

### Key Capabilities

- **Intelligent Field Mapping**: AI-driven column-to-field mapping supporting diverse CSV formats
- **Large File Handling**: Stream parsing and batch processing for files up to 10MB with 10,000+ rows
- **Progress Tracking**: Real-time feedback during upload, parsing, and AI processing
- **Error Recovery**: Retry mechanisms with exponential backoff for transient failures
- **User Experience**: Drag-and-drop upload, virtualized table preview, dark mode support
- **Type Safety**: Full TypeScript implementation across frontend and backend

### Technology Stack

**Frontend**:
- Next.js 14 (App Router)
- TypeScript 5.x
- React 18
- TanStack Table (virtualized tables)
- Tailwind CSS (styling)
- React Dropzone (file upload)

**Backend**:
- Node.js 20.x
- Express 4.x
- TypeScript 5.x
- csv-parse (streaming CSV parser)
- OpenAI SDK / Anthropic SDK / Google Generative AI SDK

**Infrastructure**:
- Docker containers (frontend + backend)
- Docker Compose (local development)
- Environment-based configuration

## Architecture

### System Architecture

The application follows a client-server architecture with clear separation between frontend UI and backend API services.

```mermaid
graph TB
    subgraph "Frontend - Next.js Application"
        UI[Upload Component]
        Preview[Preview Component]
        Results[Results Component]
        State[React State Management]
    end
    
    subgraph "Backend - Express API"
        API[Import API Endpoint]
        Parser[CSV Parser Service]
        Mapper[AI Mapper Service]
        Batch[Batch Processor]
    end
    
    subgraph "External Services"
        AI[AI Provider<br/>OpenAI/Gemini/Claude]
    end
    
    UI -->|POST /api/upload| API
    API --> Parser
    Parser --> Mapper
    Mapper --> Batch
    Batch -->|AI Request| AI
    AI -->|Mapped Data| Batch
    Batch -->|Import Result| API
    API -->|JSON Response| Results
    
    State -.->|Manages| UI
    State -.->|Manages| Preview
    State -.->|Manages| Results
```

### Data Flow

```mermaid
sequenceDiagram
    actor User
    participant UI as Frontend UI
    participant API as Backend API
    participant Parser as CSV Parser
    participant Mapper as AI Mapper
    participant AI as AI Provider
    
    User->>UI: Upload CSV file
    UI->>UI: Validate file type/size
    UI->>API: POST /api/upload (multipart/form-data)
    API->>Parser: Parse CSV stream
    Parser->>Parser: Extract headers + rows
    Parser->>API: Return parsed records
    API->>UI: Return preview data
    UI->>User: Display preview table
    
    User->>UI: Confirm import
    UI->>API: POST /api/import with parsed data
    API->>Mapper: Process records
    loop For each batch of 50 records
        Mapper->>AI: Send batch with schema
        AI->>Mapper: Return mapped records
        Mapper->>Mapper: Validate mappings
    end
    Mapper->>API: Return Import Result
    API->>UI: Return JSON response
    UI->>User: Display results summary
```

### Component Architecture

```mermaid
graph LR
    subgraph "Frontend Components"
        App[App Layout]
        Upload[UploadComponent]
        Preview[PreviewComponent]
        Results[ResultsComponent]
        Table[VirtualizedTable]
        Progress[ProgressIndicator]
    end
    
    subgraph "Frontend Services"
        APIClient[API Client]
        Validator[File Validator]
    end
    
    subgraph "Backend Services"
        Router[Express Router]
        Controller[Import Controller]
        CSVService[CSV Parser Service]
        AIService[AI Mapper Service]
        BatchService[Batch Processor]
    end
    
    App --> Upload
    App --> Preview
    App --> Results
    Preview --> Table
    Upload --> Progress
    Results --> Progress
    
    Upload --> APIClient
    Preview --> APIClient
    Results --> APIClient
    Upload --> Validator
    
    APIClient --> Router
    Router --> Controller
    Controller --> CSVService
    Controller --> AIService
    AIService --> BatchService
```

## Components and Interfaces

### Frontend Components

#### UploadComponent

**Purpose**: Handle CSV file selection and upload with validation and progress tracking.

**Props**:
```typescript
interface UploadComponentProps {
  onUploadComplete: (data: ParsedCSVData) => void;
  onError: (error: Error) => void;
}
```

**Key Features**:
- Drag-and-drop zone using react-dropzone
- File picker fallback
- Client-side validation (type, size)
- Progress bar during upload
- Error message display

**State Management**:
```typescript
interface UploadState {
  file: File | null;
  uploading: boolean;
  progress: number;
  error: string | null;
}
```

#### PreviewComponent

**Purpose**: Display parsed CSV data in a responsive, virtualized table with import confirmation.

**Props**:
```typescript
interface PreviewComponentProps {
  data: ParsedCSVData;
  onConfirmImport: () => void;
  onCancel: () => void;
}
```

**Key Features**:
- TanStack Table with virtualized rows
- Sticky headers
- Horizontal and vertical scrolling
- Row count display
- Confirm/Cancel actions

**State Management**:
```typescript
interface PreviewState {
  sortBy: string | null;
  sortOrder: 'asc' | 'desc';
  visibleColumns: string[];
}
```

#### ResultsComponent

**Purpose**: Display import results with success/failure statistics and skipped records.

**Props**:
```typescript
interface ResultsComponentProps {
  result: ImportResult;
  onNewImport: () => void;
}
```

**Key Features**:
- Success/failure counts
- Skipped records list with reasons
- Sample imported records (first 10)
- Download JSON button
- New import button

#### VirtualizedTable

**Purpose**: Reusable virtualized table component for large datasets.

**Props**:
```typescript
interface VirtualizedTableProps {
  data: Record<string, any>[];
  columns: string[];
  height?: number;
  rowHeight?: number;
}
```

**Implementation Notes**:
- Use TanStack Table's useReactTable hook
- Virtual scrolling with useVirtual from @tanstack/react-virtual
- Renders only visible rows (100px viewport buffer)
- Memoized row rendering for performance

### Backend Services

#### CSV Parser Service

**Purpose**: Stream-parse CSV files into structured records with error handling.

**Interface**:
```typescript
class CSVParserService {
  async parseCSV(fileBuffer: Buffer): Promise<ParsedCSVData>;
  async parseCSVStream(stream: ReadableStream): Promise<ParsedCSVData>;
  validateCSVStructure(data: ParsedCSVData): ValidationResult;
}
```

**Implementation Details**:
- Uses csv-parse with stream API
- Automatically detects delimiters (comma, semicolon, tab)
- Trims whitespace from headers and values
- Handles quoted fields with embedded commas
- Error handling for malformed rows with row number reporting

#### AI Mapper Service

**Purpose**: Use AI models to map CSV columns to CRM schema with validation.

**Interface**:
```typescript
class AIMapperService {
  constructor(provider: AIProvider, apiKey: string);
  async mapRecords(records: CSVRecord[]): Promise<MappingResult>;
  async mapBatch(batch: CSVRecord[]): Promise<CRMRecord[]>;
  validateMappedRecord(record: CRMRecord): ValidationResult;
}
```

**AI Provider Abstraction**:
```typescript
interface AIProvider {
  name: 'openai' | 'gemini' | 'claude';
  model: string;
  sendRequest(prompt: string, records: CSVRecord[]): Promise<AIResponse>;
}
```

**Prompt Engineering**:
- System prompt with CRM schema definition
- Validation rules for enums (crm_status, data_source)
- Date format specifications (ISO 8601)
- Multi-value handling instructions
- JSON output structure requirements
- Few-shot examples of correct mappings

#### Batch Processor

**Purpose**: Process large datasets in batches with retry logic and progress tracking.

**Interface**:
```typescript
class BatchProcessor {
  constructor(
    batchSize: number,
    maxRetries: number,
    retryDelay: number
  );
  
  async processBatches(
    records: CSVRecord[],
    processor: (batch: CSVRecord[]) => Promise<CRMRecord[]>,
    onProgress?: (progress: number) => void
  ): Promise<BatchResult>;
}
```

**Retry Strategy**:
- Exponential backoff: delay = baseDelay * (2 ^ attemptNumber)
- Base delay: 1000ms
- Max retries: 3
- Jitter: ±20% randomization to prevent thundering herd

**Rate Limiting**:
- Maximum 5 concurrent AI requests
- Sequential batch processing by default
- Configurable via environment variable

## Data Models

### Core TypeScript Interfaces

```typescript
// CSV Parsing
interface ParsedCSVData {
  headers: string[];
  rows: CSVRecord[];
  rowCount: number;
  parseErrors: ParseError[];
}

interface CSVRecord {
  [columnName: string]: string;
}

interface ParseError {
  row: number;
  column?: string;
  message: string;
}

// CRM Schema
interface CRMRecord {
  name: string;
  email: string;
  mobile: string;
  location: string;
  crm_status: CRMStatus;
  data_source: DataSource;
  project: string;
  lead_temperature: string;
  site_visit_date: string | null;  // ISO 8601
  call_back_date: string | null;   // ISO 8601
  budget: string;
  assigned_person: string;
  employee_name: string;
  remarks: string;
  crm_note: string;
}

type CRMStatus = 
  | 'GOOD_LEAD_FOLLOW_UP'
  | 'DID_NOT_CONNECT'
  | 'BAD_LEAD'
  | 'SALE_DONE';

type DataSource = 
  | 'leads_on_demand'
  | 'meridian_tower'
  | 'eden_park'
  | 'varah_swamy'
  | 'sarjapur_plots'
  | '';

// Import Results
interface ImportResult {
  success: boolean;
  processedCount: number;
  skippedCount: number;
  importedRecords: CRMRecord[];
  skippedRecords: SkippedRecord[];
  processingTime: number;  // milliseconds
  errors: ImportError[];
}

interface SkippedRecord {
  originalData: CSVRecord;
  reason: string;
  rowNumber: number;
}

interface ImportError {
  type: 'parsing' | 'validation' | 'ai' | 'network';
  message: string;
  details?: any;
}

// API Responses
interface UploadResponse {
  success: boolean;
  data?: ParsedCSVData;
  error?: string;
}

interface ImportResponse {
  success: boolean;
  result?: ImportResult;
  error?: string;
}

// AI Provider
interface AIResponse {
  mappedRecords: CRMRecord[];
  tokenUsage?: number;
  model: string;
}

// Validation
interface ValidationResult {
  valid: boolean;
  errors: ValidationError[];
}

interface ValidationError {
  field: string;
  value: any;
  message: string;
}

// Batch Processing
interface BatchResult {
  successfulRecords: CRMRecord[];
  failedBatches: FailedBatch[];
  totalBatches: number;
  successfulBatches: number;
}

interface FailedBatch {
  batchNumber: number;
  records: CSVRecord[];
  error: string;
  attempts: number;
}
```

### API Endpoint Specifications

#### POST /api/upload

**Purpose**: Upload and parse CSV file for preview.

**Request**:
- Method: POST
- Content-Type: multipart/form-data
- Body: FormData with 'file' field
- Headers: Authorization: Bearer {token}

**Response (200 OK)**:
```json
{
  "success": true,
  "data": {
    "headers": ["Name", "Email", "Phone"],
    "rows": [
      {"Name": "John Doe", "Email": "john@example.com", "Phone": "1234567890"}
    ],
    "rowCount": 1,
    "parseErrors": []
  }
}
```

**Error Responses**:
- 400: Invalid file type or malformed CSV
- 413: File size exceeds 10MB
- 401: Missing or invalid authentication token
- 500: Server processing error

#### POST /api/import

**Purpose**: Process parsed CSV data with AI mapping.

**Request**:
- Method: POST
- Content-Type: application/json
- Body: ParsedCSVData
- Headers: Authorization: Bearer {token}

**Request Body**:
```json
{
  "headers": ["Name", "Email", "Phone"],
  "rows": [
    {"Name": "John Doe", "Email": "john@example.com", "Phone": "1234567890"}
  ],
  "rowCount": 1
}
```

**Response (200 OK)**:
```json
{
  "success": true,
  "result": {
    "success": true,
    "processedCount": 100,
    "skippedCount": 5,
    "importedRecords": [
      {
        "name": "John Doe",
        "email": "john@example.com",
        "mobile": "1234567890",
        "location": "",
        "crm_status": "GOOD_LEAD_FOLLOW_UP",
        "data_source": "",
        "project": "",
        "lead_temperature": "",
        "site_visit_date": null,
        "call_back_date": null,
        "budget": "",
        "assigned_person": "",
        "employee_name": "",
        "remarks": "",
        "crm_note": ""
      }
    ],
    "skippedRecords": [
      {
        "originalData": {"Name": "Jane"},
        "reason": "Missing required field: email and mobile",
        "rowNumber": 50
      }
    ],
    "processingTime": 15000,
    "errors": []
  }
}
```

**Error Responses**:
- 400: Invalid request data
- 503: AI provider unavailable
- 504: Processing timeout (>60s)
- 500: Server error

#### GET /api/health

**Purpose**: Health check endpoint for monitoring.

**Response (200 OK)**:
```json
{
  "status": "healthy",
  "timestamp": "2024-01-15T10:30:00Z",
  "aiProvider": "openai",
  "aiProviderStatus": "connected"
}
```


## AI Prompt Design Strategy

### Prompt Structure

The AI Mapper uses a carefully designed prompt to ensure accurate and consistent field mapping across different AI providers (OpenAI, Gemini, Claude).

#### System Prompt

```
You are an expert data mapping assistant. Your task is to map CSV records to a standardized CRM schema.

CRM Schema (15 fields):
1. name: string (full name of the lead)
2. email: string (primary email address)
3. mobile: string (primary phone number)
4. location: string (city, state, or address)
5. crm_status: enum - Must be one of: GOOD_LEAD_FOLLOW_UP, DID_NOT_CONNECT, BAD_LEAD, SALE_DONE
6. data_source: enum - Must be one of: leads_on_demand, meridian_tower, eden_park, varah_swamy, sarjapur_plots, or empty string
7. project: string (project or product interest)
8. lead_temperature: string (hot, warm, cold, or descriptive text)
9. site_visit_date: string (ISO 8601 format: YYYY-MM-DD, or null)
10. call_back_date: string (ISO 8601 format: YYYY-MM-DD, or null)
11. budget: string (budget information)
12. assigned_person: string (sales rep assigned)
13. employee_name: string (employee who created the lead)
14. remarks: string (additional notes)
15. crm_note: string (system-generated notes for multi-value fields)

Validation Rules:
- crm_status MUST be exactly one of the enum values (case-sensitive)
- data_source MUST be exactly one of the enum values or empty string (case-sensitive)
- All date fields MUST be in ISO 8601 format (YYYY-MM-DD) or null if not provided
- If a CSV record contains multiple email addresses, use the first as 'email' and store others in 'crm_note' as "Additional emails: email2, email3"
- If a CSV record contains multiple phone numbers, use the first as 'mobile' and store others in 'crm_note' as "Additional phones: phone2, phone3"
- Records that lack BOTH email AND mobile should be flagged for skipping

Mapping Guidelines:
- Use intelligent matching: "Phone" → mobile, "Contact" → mobile, "Cell" → mobile
- Date flexibility: "Visit Date" → site_visit_date, "Scheduled Call" → call_back_date
- Status matching: "Hot Lead" → GOOD_LEAD_FOLLOW_UP, "Closed" → SALE_DONE, "No Answer" → DID_NOT_CONNECT
- Preserve all data: If a field has no clear mapping, add to 'remarks' or 'crm_note'
- Always output exactly 15 fields for each record
```

#### User Prompt Template

```typescript
const userPrompt = `
Map the following ${records.length} CSV records to the CRM schema.

CSV Headers: ${headers.join(', ')}

CSV Records (JSON array):
${JSON.stringify(records, null, 2)}

Requirements:
1. Return a JSON array with exactly ${records.length} mapped CRM records
2. Each record must have all 15 CRM fields
3. Validate enum fields strictly
4. Convert all dates to ISO 8601 format (YYYY-MM-DD)
5. Handle multiple values as specified in the system prompt

Example mapping:
CSV: {"Name": "John Doe", "Phone": "1234567890", "Email": "john@example.com", "Status": "Hot"}
CRM: {
  "name": "John Doe",
  "email": "john@example.com",
  "mobile": "1234567890",
  "location": "",
  "crm_status": "GOOD_LEAD_FOLLOW_UP",
  "data_source": "",
  "project": "",
  "lead_temperature": "Hot",
  "site_visit_date": null,
  "call_back_date": null,
  "budget": "",
  "assigned_person": "",
  "employee_name": "",
  "remarks": "",
  "crm_note": ""
}

Output only the JSON array, no additional text.
`;
```

### Provider-Specific Configuration

```typescript
const providerConfigs = {
  openai: {
    model: 'gpt-4o',
    temperature: 0.1,  // Low temperature for consistency
    maxTokens: 4000,
    responseFormat: { type: 'json_object' }
  },
  gemini: {
    model: 'gemini-1.5-pro',
    temperature: 0.1,
    maxTokens: 4000,
    generationConfig: {
      responseMimeType: 'application/json'
    }
  },
  claude: {
    model: 'claude-3-5-sonnet-20241022',
    temperature: 0.1,
    maxTokens: 4000
  }
};
```

### Response Parsing and Validation

```typescript
async function parseAIResponse(response: string): Promise<CRMRecord[]> {
  // 1. Extract JSON from response (handle markdown code blocks)
  const jsonMatch = response.match(/```json\n?(.*?)\n?```/s) || [null, response];
  const jsonStr = jsonMatch[1].trim();
  
  // 2. Parse JSON
  const parsed = JSON.parse(jsonStr);
  const records = Array.isArray(parsed) ? parsed : parsed.records || [];
  
  // 3. Validate each record
  return records.map(validateCRMRecord);
}

function validateCRMRecord(record: any): CRMRecord {
  // Validate required fields
  if (!record.name && !record.email && !record.mobile) {
    throw new ValidationError('Record must have at least name or contact info');
  }
  
  // Validate enums
  const validStatuses = ['GOOD_LEAD_FOLLOW_UP', 'DID_NOT_CONNECT', 'BAD_LEAD', 'SALE_DONE'];
  if (record.crm_status && !validStatuses.includes(record.crm_status)) {
    record.crm_status = 'GOOD_LEAD_FOLLOW_UP';  // Default
  }
  
  const validSources = ['leads_on_demand', 'meridian_tower', 'eden_park', 'varah_swamy', 'sarjapur_plots', ''];
  if (record.data_source && !validSources.includes(record.data_source)) {
    record.data_source = '';  // Default
  }
  
  // Validate dates
  record.site_visit_date = validateDate(record.site_visit_date);
  record.call_back_date = validateDate(record.call_back_date);
  
  return record as CRMRecord;
}

function validateDate(dateStr: any): string | null {
  if (!dateStr) return null;
  
  // Try parsing as ISO 8601
  const date = new Date(dateStr);
  if (isNaN(date.getTime())) return null;
  
  // Return in YYYY-MM-DD format
  return date.toISOString().split('T')[0];
}
```

### Error Handling Strategy

```typescript
class AIMapperError extends Error {
  constructor(
    message: string,
    public readonly batch: CSVRecord[],
    public readonly attempt: number,
    public readonly aiResponse?: string
  ) {
    super(message);
    this.name = 'AIMapperError';
  }
}

async function mapBatchWithRetry(
  batch: CSVRecord[],
  maxRetries: number = 3
): Promise<CRMRecord[]> {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      const response = await aiProvider.sendRequest(systemPrompt, userPrompt);
      return parseAIResponse(response);
    } catch (error) {
      console.error(`Batch mapping failed (attempt ${attempt}/${maxRetries}):`, error);
      
      if (attempt === maxRetries) {
        throw new AIMapperError(
          `Failed to map batch after ${maxRetries} attempts`,
          batch,
          attempt,
          error.response
        );
      }
      
      // Exponential backoff: 1s, 2s, 4s
      const delay = 1000 * Math.pow(2, attempt - 1);
      await sleep(delay);
    }
  }
}
```

## Error Handling

### Error Categories

The system handles four categories of errors with specific strategies:

#### 1. Parsing Errors

**Source**: CSV_Parser encounters malformed CSV structure

**Handling**:
- Catch errors during stream parsing
- Extract row number from parser state
- Return detailed error with row number and column if available
- Allow user to fix CSV and retry
- Log parsing errors for debugging

**Example**:
```typescript
try {
  const parsed = await csvParser.parseCSV(fileBuffer);
} catch (error) {
  return {
    success: false,
    error: `CSV parsing failed at row ${error.row}: ${error.message}`
  };
}
```

#### 2. Validation Errors

**Source**: Data fails CRM schema validation

**Handling**:
- Validate each mapped record
- Collect all validation errors
- Skip invalid records and include in skippedRecords
- Continue processing valid records
- Return summary with skip reasons

**Example**:
```typescript
const validationResult = validateCRMRecord(mappedRecord);
if (!validationResult.valid) {
  skippedRecords.push({
    originalData: csvRecord,
    reason: validationResult.errors.map(e => e.message).join('; '),
    rowNumber: index + 1
  });
  continue;
}
```

#### 3. AI Provider Errors

**Source**: AI API failures (rate limits, timeouts, invalid responses)

**Handling**:
- Implement retry logic with exponential backoff
- Maximum 3 retry attempts per batch
- Log AI responses for debugging
- Mark batch as failed after max retries
- Return 503 error to client if all batches fail

**Example**:
```typescript
if (error.code === 'rate_limit_exceeded') {
  await sleep(retryDelay);
  continue;  // Retry
}

if (error.code === 'invalid_response') {
  logger.error('Invalid AI response:', { batch, response: error.response });
  failedBatches.push({ batch, error: 'Invalid AI response' });
  continue;  // Skip batch
}
```

#### 4. Network Errors

**Source**: Frontend-backend communication failures

**Handling**:
- Display user-friendly error messages
- Show retry button
- Preserve uploaded file data in state
- Log errors with request details
- Implement request timeout (60s)

**Example**:
```typescript
try {
  const response = await fetch('/api/import', {
    method: 'POST',
    body: formData,
    signal: AbortSignal.timeout(60000)
  });
} catch (error) {
  if (error.name === 'TimeoutError') {
    setError('Import timed out. Please try with a smaller file.');
  } else {
    setError('Network error. Please check your connection and retry.');
  }
  setShowRetryButton(true);
}
```

### Error Response Format

All API errors follow a consistent format:

```typescript
interface ErrorResponse {
  success: false;
  error: string;           // User-friendly message
  errorCode: string;       // Machine-readable code
  details?: any;           // Additional context (dev mode only)
  timestamp: string;       // ISO 8601 timestamp
}
```

**Example Error Responses**:

```json
{
  "success": false,
  "error": "File type not supported. Please upload a CSV file.",
  "errorCode": "INVALID_FILE_TYPE",
  "timestamp": "2024-01-15T10:30:00Z"
}
```

```json
{
  "success": false,
  "error": "AI service temporarily unavailable. Please try again in a few minutes.",
  "errorCode": "AI_PROVIDER_UNAVAILABLE",
  "details": {
    "provider": "openai",
    "statusCode": 503
  },
  "timestamp": "2024-01-15T10:30:00Z"
}
```

### Logging Strategy

```typescript
interface LogEntry {
  timestamp: string;
  level: 'info' | 'warn' | 'error';
  component: string;
  action: string;
  details: Record<string, any>;
  requestId?: string;
}

// Example: Request logging
logger.info('import_request', {
  fileSize: file.size,
  rowCount: parsedData.rowCount,
  requestId: req.id
});

// Example: AI provider logging (no PII)
logger.info('ai_mapping_complete', {
  batchNumber: batchIndex,
  recordCount: batch.length,
  tokensUsed: response.tokenUsage,
  processingTime: elapsed,
  requestId: req.id
});

// Example: Error logging
logger.error('batch_mapping_failed', {
  batchNumber: batchIndex,
  attempt: attemptNumber,
  errorType: error.name,
  errorMessage: error.message,
  requestId: req.id
});
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: File Type Validation Rejects Non-CSV Files

*For any* uploaded file with a non-CSV MIME type or file extension (not .csv or .txt), the Upload_Component should display an error message and prevent upload.

**Validates: Requirements 1.3**

### Property 2: CSV Parsing Round-Trip Preservation

*For any* valid CSV structure with headers and data rows, parsing the CSV and then serializing the parsed records back to CSV format should preserve the original structure and content.

**Validates: Requirements 2.1**

### Property 3: Complete CRM Field Mapping

*For any* CSV record that is successfully mapped, the resulting CRM_Record must contain all 15 standard CRM fields (name, email, mobile, location, crm_status, data_source, project, lead_temperature, site_visit_date, call_back_date, budget, assigned_person, employee_name, remarks, crm_note).

**Validates: Requirements 3.3**

### Property 4: Enum Field Validation

*For any* mapped CRM_Record, the crm_status field must be exactly one of [GOOD_LEAD_FOLLOW_UP, DID_NOT_CONNECT, BAD_LEAD, SALE_DONE] and the data_source field must be exactly one of [leads_on_demand, meridian_tower, eden_park, varah_swamy, sarjapur_plots, ''], or the validation should fail.

**Validates: Requirements 3.4, 3.5**

### Property 5: Date Format Standardization

*For any* date field (site_visit_date, call_back_date) in a mapped CRM_Record, the value must either be null or a valid ISO 8601 date string in YYYY-MM-DD format.

**Validates: Requirements 3.6**

### Property 6: Multi-Value Contact Information Handling

*For any* CSV record containing multiple email addresses or multiple phone numbers, the first value should be stored in the primary field (email or mobile) and all additional values should be stored in the crm_note field with appropriate labels ("Additional emails:" or "Additional phones:").

**Validates: Requirements 3.7, 3.8**

### Property 7: Record Skipping Without Contact Information

*For any* CSV record that lacks both an email address AND a mobile number, the AI_Mapper should skip the record and include it in the skippedRecords list with an appropriate reason.

**Validates: Requirements 3.9**

### Property 8: One-to-One Row Mapping

*For any* set of CSV records processed, the total number of mapped CRM_Records plus the number of skipped records should equal the original CSV row count, preserving the single-row format.

**Validates: Requirements 3.10**

### Property 9: Consistent Batch Size Division

*For any* total number of CSV records N, when divided into batches of size 50, the Batch_Processor should create ceil(N/50) batches, where all batches except possibly the last contain exactly 50 records.

**Validates: Requirements 4.1**

### Property 10: Retry with Exponential Backoff

*For any* batch that fails processing, the Batch_Processor should retry up to 3 times with exponentially increasing delays (1s, 2s, 4s) before marking the batch as failed.

**Validates: Requirements 4.2**

### Property 11: Progress Calculation Accuracy

*For any* number of total batches T and completed batches C, the progress percentage should equal (C / T) * 100, rounded to the nearest integer.

**Validates: Requirements 4.5**

### Property 12: Invalid CSV Error Response

*For any* CSV file that fails parsing due to malformed structure, the Import_API should return a 400 HTTP status code with a descriptive error message.

**Validates: Requirements 5.3**

### Property 13: Request Logging Completeness

*For any* API request to the Import_API, the system should log an entry containing at minimum: timestamp, file size, and processing duration.

**Validates: Requirements 5.7**

### Property 14: Skipped Records Display Completeness

*For any* import result with skipped records, the Results_Component should display all skipped records with their corresponding skip reasons.

**Validates: Requirements 6.3**

### Property 15: Parsing Error Row Number Reporting

*For any* CSV parsing error, the error message should include the specific row number where the parsing failure occurred.

**Validates: Requirements 7.1**

### Property 16: MIME Type Validation

*For any* file uploaded to the Import_API, the system should validate the MIME type before processing and reject files with non-CSV MIME types.

**Validates: Requirements 14.1**

### Property 17: Path Sanitization Security

*For any* file path that contains directory traversal patterns (../, ..\, etc.), the Import_API should sanitize or reject the path to prevent directory traversal attacks.

**Validates: Requirements 14.2**

### Property 18: PII Exclusion from Logs

*For any* log entry generated by the system, the entry should not contain personally identifiable information patterns (email addresses, phone numbers, or other PII).

**Validates: Requirements 14.4**

### Property 19: Authentication Requirement

*For any* request to the Import_API without a valid bearer token in the Authorization header, the API should return a 401 Unauthorized response.

**Validates: Requirements 14.5**

## Testing Strategy

The CSV Importer employs a comprehensive dual testing approach combining traditional unit tests with property-based testing to ensure correctness, reliability, and maintainability.

### Testing Approach Overview

**Unit Tests**: Verify specific examples, edge cases, error conditions, and integration points between components.

**Property Tests**: Verify universal properties that should hold for all inputs through randomized testing with minimum 100 iterations per property.

These approaches are complementary—unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across the input space.

### Property-Based Testing Configuration

**Framework Selection**:
- **JavaScript/TypeScript**: fast-check library
- Minimum 100 iterations per property test due to randomization
- Each test must reference its design document property with the tag format:
  - `// Feature: ai-csv-importer, Property {number}: {property_text}`

**Example Property Test**:

```typescript
import fc from 'fast-check';

// Feature: ai-csv-importer, Property 3: Complete CRM Field Mapping
describe('AI Mapper - Complete Field Mapping', () => {
  it('should map all CSV records to CRM records with exactly 15 fields', () => {
    fc.assert(
      fc.property(
        fc.array(csvRecordArbitrary(), { minLength: 1, maxLength: 100 }),
        async (csvRecords) => {
          const mapper = new AIMapperService(mockAIProvider);
          const result = await mapper.mapRecords(csvRecords);
          
          // Every successfully mapped record should have all 15 fields
          result.importedRecords.forEach(record => {
            expect(Object.keys(record)).toHaveLength(15);
            expect(record).toHaveProperty('name');
            expect(record).toHaveProperty('email');
            expect(record).toHaveProperty('mobile');
            expect(record).toHaveProperty('location');
            expect(record).toHaveProperty('crm_status');
            expect(record).toHaveProperty('data_source');
            expect(record).toHaveProperty('project');
            expect(record).toHaveProperty('lead_temperature');
            expect(record).toHaveProperty('site_visit_date');
            expect(record).toHaveProperty('call_back_date');
            expect(record).toHaveProperty('budget');
            expect(record).toHaveProperty('assigned_person');
            expect(record).toHaveProperty('employee_name');
            expect(record).toHaveProperty('remarks');
            expect(record).toHaveProperty('crm_note');
          });
        }
      ),
      { numRuns: 100 }
    );
  });
});
```

### Unit Test Coverage

#### Frontend Components

**UploadComponent**:
- File picker renders and accepts CSV files
- Drag-and-drop zone renders correctly
- Non-CSV files trigger error messages
- Files exceeding 10MB trigger size error
- Progress indicator displays during upload
- .csv and .txt extensions are accepted
- Dark mode theme is applied when enabled

**PreviewComponent**:
- Parsed data renders in table format
- Row count displays correctly
- Confirm and Cancel buttons are present
- Virtualization activates for datasets > 100 rows
- Horizontal scrolling works for wide data
- Vertical scrolling works for long data

**ResultsComponent**:
- Success count displays correctly
- Skipped count displays correctly
- First 10 imported records display
- Download JSON button is present
- Error messages display when import fails
- Retry button appears on error

#### Backend Services

**CSVParserService**:
- Valid CSV with standard format parses correctly
- CSV with quoted fields parses correctly
- CSV with embedded commas in quotes parses correctly
- Malformed CSV returns error with row number
- Empty CSV is handled gracefully
- Large files (>1MB) use streaming
- Different delimiters (comma, semicolon, tab) are detected

**AIMapperService**:
- Batch size of 50 is respected
- Multiple emails stored in crm_note
- Multiple phones stored in crm_note
- Records without email AND mobile are skipped
- Invalid crm_status values default to GOOD_LEAD_FOLLOW_UP
- Invalid data_source values default to empty string
- Unparseable dates are set to null
- AI provider unavailable triggers retry
- System prompt includes CRM schema
- System prompt includes validation rules
- System prompt includes mapping examples
- System prompt requests JSON output
- System prompt includes multi-value instructions
- System prompt specifies date format

**BatchProcessor**:
- Batches are processed sequentially
- Failed batches retry up to 3 times
- Exponential backoff delays are correct (1s, 2s, 4s)
- Progress percentage is calculated accurately
- After 3 failed retries, batch is marked as failed
- Concurrent AI requests are limited to 5

#### API Endpoints

**POST /api/upload**:
- Accepts multipart/form-data with CSV file
- Returns 200 with parsed data for valid CSV
- Returns 400 for invalid file type
- Returns 413 for file > 10MB
- Returns 401 without valid bearer token
- CORS headers are present
- Request is logged with timestamp, size, duration

**POST /api/import**:
- Accepts JSON with parsed CSV data
- Returns 200 with Import_Result for successful processing
- Returns 400 for invalid request data
- Returns 503 when AI provider is unavailable
- Returns 504 when processing exceeds 60 seconds
- Logs include timestamp, record count, processing time

**GET /api/health**:
- Returns 200 with status information
- Includes AI provider status
- Includes timestamp

### Integration Tests

**End-to-End Import Flow**:
1. Upload CSV file → Parse → Preview
2. Confirm import → AI mapping → Results
3. Verify complete flow with sample CSV
4. Verify error handling at each stage
5. Verify data persistence is not used (files not stored)

**AI Provider Integration**:
- Test with actual OpenAI API (integration test suite)
- Test with actual Gemini API (integration test suite)
- Test with actual Claude API (integration test suite)
- Verify response parsing and validation
- Verify error handling for API failures

### Test Coverage Goals

- **Backend Services**: Minimum 80% code coverage
- **Frontend Components**: Snapshot tests for all components
- **Critical Paths**: 100% coverage for CSV parsing, AI mapping, validation
- **Error Handling**: All error scenarios have dedicated tests

### Test Execution

```bash
# Run all tests
npm test

# Run with coverage
npm run test:coverage

# Run property tests only
npm run test:properties

# Run integration tests
npm run test:integration

# Run specific test suite
npm test -- CSVParserService
```

### Continuous Integration

All tests must pass before merging:
- Unit tests
- Property tests (minimum 100 iterations)
- Integration tests
- Code coverage threshold (80% backend)
- TypeScript compilation
- Linting


## Deployment Architecture

### Containerization Strategy

The application uses Docker for consistent deployment across development, staging, and production environments.

```mermaid
graph TB
    subgraph "Docker Compose Stack"
        FE[Frontend Container<br/>Next.js<br/>Port 3000]
        BE[Backend Container<br/>Express API<br/>Port 4000]
    end
    
    subgraph "External Services"
        AI[AI Provider APIs<br/>OpenAI/Gemini/Claude]
        CRM[GrowEasy CRM<br/>Database]
    end
    
    FE -->|API Calls| BE
    BE -->|AI Requests| AI
    BE -->|Store Leads| CRM
    
    Internet -->|HTTPS| FE
```

### Docker Configuration

#### Frontend Dockerfile

```dockerfile
# .docker/frontend/Dockerfile
FROM node:20-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./
RUN npm ci --only=production

# Copy source code
COPY . .

# Build Next.js application
RUN npm run build

# Production image
FROM node:20-alpine

WORKDIR /app

# Copy built application
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./package.json
COPY --from=builder /app/public ./public

# Set environment variables
ENV NODE_ENV=production
ENV PORT=3000

EXPOSE 3000

CMD ["npm", "start"]
```

#### Backend Dockerfile

```dockerfile
# .docker/backend/Dockerfile
FROM node:20-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./
RUN npm ci --only=production

# Copy TypeScript source
COPY tsconfig.json ./
COPY src ./src

# Build TypeScript to JavaScript
RUN npm run build

# Production image
FROM node:20-alpine

WORKDIR /app

# Copy built application
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./package.json

# Set environment variables
ENV NODE_ENV=production
ENV PORT=4000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD node -e "require('http').get('http://localhost:4000/api/health', (r) => r.statusCode === 200 ? process.exit(0) : process.exit(1))"

EXPOSE 4000

CMD ["node", "dist/index.js"]
```

#### Docker Compose Configuration

```yaml
# docker-compose.yml
version: '3.9'

services:
  frontend:
    build:
      context: ./frontend
      dockerfile: ../.docker/frontend/Dockerfile
    ports:
      - "3000:3000"
    environment:
      - NEXT_PUBLIC_API_URL=http://backend:4000
    depends_on:
      - backend
    networks:
      - app-network
    restart: unless-stopped

  backend:
    build:
      context: ./backend
      dockerfile: ../.docker/backend/Dockerfile
    ports:
      - "4000:4000"
    environment:
      - NODE_ENV=production
      - PORT=4000
      - AI_PROVIDER=${AI_PROVIDER:-openai}
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - GEMINI_API_KEY=${GEMINI_API_KEY}
      - CLAUDE_API_KEY=${CLAUDE_API_KEY}
      - JWT_SECRET=${JWT_SECRET}
      - MAX_FILE_SIZE=10485760  # 10MB in bytes
      - BATCH_SIZE=50
      - MAX_RETRIES=3
      - REQUEST_TIMEOUT=60000
      - MAX_CONCURRENT_AI_REQUESTS=5
    networks:
      - app-network
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "node", "-e", "require('http').get('http://localhost:4000/api/health')"]
      interval: 30s
      timeout: 3s
      retries: 3
      start_period: 10s

networks:
  app-network:
    driver: bridge
```

### Environment Variables

#### Frontend (.env.local)

```bash
# API Configuration
NEXT_PUBLIC_API_URL=http://localhost:4000

# Feature Flags
NEXT_PUBLIC_ENABLE_DARK_MODE=true
NEXT_PUBLIC_MAX_FILE_SIZE_MB=10
```

#### Backend (.env)

```bash
# Server Configuration
NODE_ENV=production
PORT=4000

# AI Provider Selection (openai | gemini | claude)
AI_PROVIDER=openai

# AI Provider API Keys (only one required based on AI_PROVIDER)
OPENAI_API_KEY=sk-...
GEMINI_API_KEY=...
CLAUDE_API_KEY=...

# Authentication
JWT_SECRET=your-secret-key-here

# Processing Configuration
MAX_FILE_SIZE=10485760          # 10MB in bytes
BATCH_SIZE=50                   # Records per AI request
MAX_RETRIES=3                   # Retry attempts for failed batches
REQUEST_TIMEOUT=60000           # 60 seconds
MAX_CONCURRENT_AI_REQUESTS=5    # Rate limiting

# Logging
LOG_LEVEL=info                  # debug | info | warn | error
LOG_FORMAT=json                 # json | pretty

# CORS Configuration
CORS_ORIGIN=http://localhost:3000

# CRM Integration (future)
CRM_API_URL=
CRM_API_KEY=
```

### Deployment Steps

#### Local Development

```bash
# 1. Clone repository
git clone <repository-url>
cd ai-csv-importer

# 2. Setup environment variables
cp .env.example .env
# Edit .env with your API keys

# 3. Start services with Docker Compose
docker-compose up --build

# 4. Access application
# Frontend: http://localhost:3000
# Backend: http://localhost:4000
# Health Check: http://localhost:4000/api/health
```

#### Production Deployment

```bash
# 1. Build production images
docker-compose -f docker-compose.prod.yml build

# 2. Tag images
docker tag ai-csv-importer-frontend:latest registry.example.com/ai-csv-importer-frontend:v1.0.0
docker tag ai-csv-importer-backend:latest registry.example.com/ai-csv-importer-backend:v1.0.0

# 3. Push to registry
docker push registry.example.com/ai-csv-importer-frontend:v1.0.0
docker push registry.example.com/ai-csv-importer-backend:v1.0.0

# 4. Deploy to production (example with docker-compose)
docker-compose -f docker-compose.prod.yml up -d

# 5. Verify deployment
curl http://your-domain.com/api/health
```

### Infrastructure Considerations

#### Resource Requirements

**Frontend Container**:
- CPU: 0.5 cores
- Memory: 512MB
- Storage: 200MB

**Backend Container**:
- CPU: 1 core (2 cores for high load)
- Memory: 1GB (2GB recommended for large files)
- Storage: 500MB

#### Scaling Strategy

**Horizontal Scaling**:
- Frontend: Scale multiple instances behind load balancer
- Backend: Scale multiple instances with shared AI rate limiting
- Use Redis for distributed rate limiting (future enhancement)

**Vertical Scaling**:
- Increase memory for backend to handle larger CSV files
- Increase CPU for faster AI processing

#### Monitoring and Observability

**Health Checks**:
- Backend: `/api/health` endpoint
- Frontend: Next.js built-in health check
- Docker healthcheck configuration included

**Logging**:
- Structured JSON logs for production
- Log aggregation with log levels (info, warn, error)
- Request IDs for distributed tracing
- No PII in logs (security requirement)

**Metrics** (recommended):
- Request count and latency
- File size distribution
- AI provider response times
- Error rates by category
- Batch processing success rate

### Security Considerations

#### Network Security

- All production traffic over HTTPS/TLS
- Backend API requires authentication (Bearer token)
- CORS configured for specific origins only
- Rate limiting on API endpoints (future enhancement)

#### Data Security

- Files not persisted to disk after processing
- File paths sanitized to prevent traversal attacks
- MIME type validation before processing
- No PII in application logs
- Environment variables for sensitive keys

#### Container Security

- Non-root user in containers (future enhancement)
- Minimal base images (Alpine Linux)
- Regular security updates
- Multi-stage builds to reduce attack surface
- Health checks for automatic recovery

### Backup and Recovery

**Data Persistence**:
- No persistent data storage (stateless application)
- Import results returned to client immediately
- Client responsible for storing Import_Result JSON

**Disaster Recovery**:
- Container orchestration handles automatic restart
- Health checks trigger container replacement
- Quick recovery due to stateless architecture

### Maintenance and Updates

**Zero-Downtime Deployment**:
1. Deploy new version alongside old version
2. Health check confirms new version is ready
3. Route traffic to new version
4. Terminate old version

**Database Migrations**:
- Not applicable (stateless application)
- Future CRM integration will require migration strategy

**Rollback Strategy**:
- Keep previous Docker image versions
- Rollback by redeploying previous version
- Environment variables preserved across versions

## Performance Optimization

### Frontend Performance

**Code Splitting**:
- Next.js automatic code splitting
- Lazy load components with React.lazy()
- Dynamic imports for large libraries

**Asset Optimization**:
- Image optimization with Next.js Image component
- Font optimization with next/font
- CSS minification in production builds

**Rendering Strategy**:
- Server-side rendering for initial page load
- Client-side rendering for interactive components
- Virtualized table rendering for large datasets

### Backend Performance

**Stream Processing**:
- Stream-parse CSV files >1MB
- Process data as it arrives (no full buffering)
- Garbage collection pauses for memory management

**Batch Processing**:
- Optimal batch size (50 records) balances API calls and response time
- Sequential processing prevents rate limiting
- Concurrent AI requests limited to 5

**Caching Strategy** (future enhancement):
- Cache AI responses for identical CSV structures
- Cache-Control headers for static assets
- Redis for distributed caching

### Database Optimization (future CRM integration)

- Bulk insert for imported leads
- Indexed fields for search performance
- Connection pooling for concurrent requests

## Future Enhancements

### Phase 2 Features

1. **Direct CRM Integration**
   - Automatically insert imported leads into GrowEasy CRM database
   - Lead deduplication logic
   - Audit trail for imports

2. **Advanced Mapping**
   - User-defined mapping templates
   - Save and reuse mappings for recurring CSV formats
   - Mapping validation preview before import

3. **Enhanced Error Handling**
   - Partial import support (continue on errors)
   - Detailed validation reports
   - Row-level error annotations in preview

4. **Performance Improvements**
   - Parallel batch processing with rate limit coordination
   - Response caching for repeated CSV structures
   - Incremental processing for very large files (>10K rows)

5. **User Management**
   - Role-based access control
   - Import history per user
   - Usage analytics and reporting

### Phase 3 Features

1. **Multi-format Support**
   - Excel (.xlsx) file support
   - JSON file support
   - API integration for data sources

2. **Advanced AI Features**
   - Custom field mapping instructions per import
   - Confidence scores for mappings
   - Interactive mapping correction

3. **Workflow Automation**
   - Scheduled imports
   - Email notifications for import completion
   - Webhook integration for downstream systems

## Appendix

### Technology Justification

**Next.js**: 
- React framework with excellent developer experience
- Built-in API routes (not used, separate backend preferred)
- Automatic code splitting and optimization
- Strong TypeScript support

**Express**:
- Lightweight, flexible backend framework
- Large ecosystem of middleware
- Easy to test and maintain
- Excellent TypeScript support

**TanStack Table**:
- Best-in-class virtualization support
- Flexible and performant
- Strong TypeScript types
- Minimal bundle size

**csv-parse**:
- Streaming API for large files
- Robust error handling
- Automatic delimiter detection
- Well-maintained and popular

**fast-check**:
- Leading property-based testing library for JavaScript
- Excellent TypeScript support
- Rich set of built-in generators
- Shrinking support for minimal failing examples

### Development Standards

**Code Style**:
- ESLint with TypeScript rules
- Prettier for formatting
- Consistent naming: camelCase for variables, PascalCase for types/components
- Functional components with hooks (React)

**Git Workflow**:
- Feature branches from `main`
- Pull requests require review and passing tests
- Semantic versioning for releases
- Conventional commits for changelog generation

**Documentation**:
- JSDoc comments for public APIs
- README with setup instructions
- API documentation with request/response examples
- Inline comments for complex logic

### Glossary Reference

All terms defined in the requirements glossary are used consistently throughout the implementation:

- **CSV_Importer**: Complete system (frontend + backend)
- **Upload_Component**: Frontend file upload component
- **Preview_Component**: Frontend data preview component
- **Import_API**: Backend REST API
- **CSV_Parser**: Backend CSV parsing service
- **AI_Mapper**: Backend AI mapping service
- **Batch_Processor**: Backend batch processing service
- **CRM_Record**: Standardized 15-field lead record
- **Valid_CSV**: Properly formatted CSV file
- **AI_Provider**: OpenAI, Gemini, or Claude API
- **Import_Result**: JSON response with import statistics

