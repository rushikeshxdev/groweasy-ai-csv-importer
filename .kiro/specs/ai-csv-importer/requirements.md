# Requirements Document

## Introduction

The AI-powered CSV Importer enables GrowEasy CRM users to import lead data from CSV files with varying formats, column names, and structures. The system uses AI to intelligently map arbitrary CSV columns to standardized CRM fields, eliminating manual field mapping and reducing data entry errors.

## Glossary

- **CSV_Importer**: The complete system including frontend UI and backend API
- **Upload_Component**: Frontend component handling file selection and upload
- **Preview_Component**: Frontend component displaying parsed CSV data
- **Import_API**: Backend REST API endpoint accepting CSV files
- **CSV_Parser**: Backend service parsing CSV files into records
- **AI_Mapper**: Backend service using AI models to map CSV fields to CRM schema
- **Batch_Processor**: Backend service processing records in configurable batches
- **CRM_Record**: Standardized lead record with GrowEasy schema
- **Valid_CSV**: CSV file with proper structure (headers, comma-separated values)
- **AI_Provider**: OpenAI, Gemini, or Claude API service
- **Import_Result**: JSON response containing parsed records, skipped records, and statistics

## Requirements

### Requirement 1: CSV File Upload

**User Story:** As a CRM user, I want to upload CSV files through an intuitive interface, so that I can import lead data without technical complexity.

#### Acceptance Criteria

1. THE Upload_Component SHALL provide a file picker for CSV selection
2. THE Upload_Component SHALL provide a drag-and-drop zone for CSV files
3. WHEN a non-CSV file is selected, THE Upload_Component SHALL display an error message
4. WHEN a file exceeds 10MB, THE Upload_Component SHALL display a size limit error
5. WHEN upload starts, THE Upload_Component SHALL display a progress indicator
6. THE Upload_Component SHALL support .csv and .txt file extensions

### Requirement 2: CSV Parsing and Preview

**User Story:** As a CRM user, I want to preview my CSV data before importing, so that I can verify the data is correct.

#### Acceptance Criteria

1. WHEN a Valid_CSV is uploaded, THE CSV_Parser SHALL parse it into structured records
2. THE Preview_Component SHALL display parsed data in a responsive table
3. THE Preview_Component SHALL provide horizontal scrolling for wide datasets
4. THE Preview_Component SHALL provide vertical scrolling for long datasets
5. THE Preview_Component SHALL maintain sticky column headers during vertical scrolling
6. THE Preview_Component SHALL display the total row count
7. WHERE the dataset exceeds 100 rows, THE Preview_Component SHALL implement virtualized rendering

### Requirement 3: AI-Powered Field Mapping

**User Story:** As a CRM user, I want the system to automatically map CSV columns to CRM fields, so that I don't need to manually configure field mappings.

#### Acceptance Criteria

1. WHEN import is confirmed, THE AI_Mapper SHALL send CSV records to the AI_Provider in batches
2. THE AI_Mapper SHALL use a batch size of 50 records per API call
3. THE AI_Mapper SHALL map CSV fields to the 15 standard CRM_Record fields
4. THE AI_Mapper SHALL validate crm_status values against the allowed enum: GOOD_LEAD_FOLLOW_UP, DID_NOT_CONNECT, BAD_LEAD, SALE_DONE
5. THE AI_Mapper SHALL validate data_source values against the allowed enum: leads_on_demand, meridian_tower, eden_park, varah_swamy, sarjapur_plots, or blank
6. THE AI_Mapper SHALL convert date fields to JavaScript-compatible ISO 8601 format
7. WHEN a CSV record contains multiple email addresses, THE AI_Mapper SHALL store additional emails in crm_note
8. WHEN a CSV record contains multiple phone numbers, THE AI_Mapper SHALL store additional phones in crm_note
9. WHEN a CSV record lacks both email and mobile, THE AI_Mapper SHALL skip the record
10. THE AI_Mapper SHALL preserve the single-row format from the CSV

### Requirement 4: Batch Processing

**User Story:** As a CRM user, I want large CSV files to be processed efficiently, so that imports complete in reasonable time without overwhelming the AI service.

#### Acceptance Criteria

1. THE Batch_Processor SHALL divide CSV records into batches of 50 records
2. WHEN processing a batch fails, THE Batch_Processor SHALL retry up to 3 times with exponential backoff
3. THE Batch_Processor SHALL process batches sequentially to respect API rate limits
4. WHEN a batch retry fails after 3 attempts, THE Batch_Processor SHALL mark those records as failed
5. THE Batch_Processor SHALL track progress as a percentage of completed batches

### Requirement 5: Import API Design

**User Story:** As a frontend developer, I want a well-designed REST API, so that I can integrate the importer into the application reliably.

#### Acceptance Criteria

1. THE Import_API SHALL accept CSV files via multipart/form-data POST requests
2. THE Import_API SHALL return Import_Result as JSON with 200 status for successful processing
3. WHEN an invalid CSV is uploaded, THE Import_API SHALL return a 400 error with descriptive message
4. WHEN the AI_Provider is unavailable, THE Import_API SHALL return a 503 error
5. WHEN processing exceeds 60 seconds, THE Import_API SHALL return a 504 timeout error
6. THE Import_API SHALL include CORS headers for cross-origin requests
7. THE Import_API SHALL log all requests with timestamp, file size, and processing duration

### Requirement 6: Import Results Display

**User Story:** As a CRM user, I want to see detailed import results, so that I understand what data was imported and what was skipped.

#### Acceptance Criteria

1. WHEN import completes, THE Preview_Component SHALL display the total count of successfully imported records
2. THE Preview_Component SHALL display the count of skipped records
3. THE Preview_Component SHALL display a list of skipped records with skip reasons
4. THE Preview_Component SHALL display the first 10 successfully imported CRM_Records
5. THE Preview_Component SHALL provide a download button for the complete Import_Result as JSON
6. WHEN import fails, THE Preview_Component SHALL display the error message and retry button

### Requirement 7: Error Handling and Validation

**User Story:** As a CRM user, I want clear error messages when something goes wrong, so that I can correct issues and retry.

#### Acceptance Criteria

1. WHEN the CSV_Parser encounters malformed CSV, THE CSV_Importer SHALL display the row number and parsing error
2. WHEN the AI_Provider returns an invalid response, THE AI_Mapper SHALL log the error and mark the batch as failed
3. WHEN network errors occur, THE Upload_Component SHALL display a retry button
4. THE CSV_Importer SHALL validate that all CRM_Record fields match their expected data types
5. WHEN a date field cannot be parsed, THE AI_Mapper SHALL set the field to null and log a warning

### Requirement 8: User Experience Enhancements

**User Story:** As a CRM user, I want smooth interactions and visual feedback, so that I have confidence in the system's operation.

#### Acceptance Criteria

1. WHEN any asynchronous operation is in progress, THE CSV_Importer SHALL display a loading indicator
2. THE CSV_Importer SHALL display a progress bar showing batch processing percentage
3. THE CSV_Importer SHALL maintain UI responsiveness during file parsing and upload
4. WHERE dark mode is enabled in the browser, THE CSV_Importer SHALL render with dark theme
5. WHEN import completes successfully, THE CSV_Importer SHALL display a success notification
6. THE CSV_Importer SHALL provide navigation between steps: Upload → Preview → Confirm → Results

### Requirement 9: Type Safety and Code Quality

**User Story:** As a developer maintaining this codebase, I want strong typing and clear code structure, so that I can understand and modify the code safely.

#### Acceptance Criteria

1. THE CSV_Importer SHALL use TypeScript for all frontend code
2. THE CSV_Importer SHALL use TypeScript for all backend code
3. THE CSV_Importer SHALL define interfaces for CRM_Record, Import_Result, and API responses
4. THE CSV_Importer SHALL enable strict TypeScript compiler options
5. THE CSV_Importer SHALL follow consistent naming conventions across the codebase
6. THE CSV_Importer SHALL include JSDoc comments for public functions and components

### Requirement 10: Testing and Quality Assurance

**User Story:** As a developer, I want automated tests, so that I can verify functionality and prevent regressions.

#### Acceptance Criteria

1. THE CSV_Importer SHALL include unit tests for the AI_Mapper field mapping logic
2. THE CSV_Importer SHALL include unit tests for CSV_Parser edge cases
3. THE CSV_Importer SHALL include integration tests for the Import_API endpoints
4. THE CSV_Importer SHALL achieve at least 80% code coverage for backend services
5. THE CSV_Importer SHALL include snapshot tests for frontend components
6. WHEN tests fail, THE CSV_Importer SHALL provide clear failure messages

### Requirement 11: Deployment and Operations

**User Story:** As a DevOps engineer, I want containerized applications with clear deployment instructions, so that I can deploy and run the system reliably.

#### Acceptance Criteria

1. THE CSV_Importer SHALL provide a Dockerfile for the backend service
2. THE CSV_Importer SHALL provide a Dockerfile for the frontend application
3. THE CSV_Importer SHALL provide a docker-compose.yml for local development
4. THE CSV_Importer SHALL include environment variable configuration for AI_Provider API keys
5. THE CSV_Importer SHALL include a comprehensive README with setup and deployment instructions
6. THE CSV_Importer SHALL specify Node.js version requirements in package.json engines field

### Requirement 12: AI Prompt Engineering

**User Story:** As a system integrator, I want effective AI prompts, so that field mapping accuracy meets user expectations.

#### Acceptance Criteria

1. THE AI_Mapper SHALL provide the AI_Provider with the complete CRM schema definition
2. THE AI_Mapper SHALL instruct the AI_Provider about validation rules for crm_status and data_source
3. THE AI_Mapper SHALL provide examples of correct field mappings in the prompt
4. THE AI_Mapper SHALL request structured JSON output from the AI_Provider
5. THE AI_Mapper SHALL include instructions about handling multiple values in crm_note
6. THE AI_Mapper SHALL specify date format requirements in the prompt
7. WHEN the AI_Provider returns ambiguous mappings, THE AI_Mapper SHALL log the issue for review

### Requirement 13: Performance and Scalability

**User Story:** As a CRM administrator, I want the importer to handle large files efficiently, so that bulk imports don't disrupt operations.

#### Acceptance Criteria

1. THE CSV_Parser SHALL stream-parse CSV files larger than 1MB
2. THE CSV_Importer SHALL process files with up to 10,000 rows within 5 minutes
3. THE Preview_Component SHALL render the initial preview within 2 seconds for files under 1MB
4. THE Import_API SHALL limit concurrent AI_Provider requests to 5 to avoid rate limiting
5. WHERE memory usage exceeds 512MB, THE Batch_Processor SHALL implement garbage collection pauses

### Requirement 14: Security and Data Privacy

**User Story:** As a security officer, I want proper data handling and access controls, so that customer data remains protected.

#### Acceptance Criteria

1. THE Import_API SHALL validate file MIME types before processing
2. THE Import_API SHALL sanitize file paths to prevent directory traversal
3. THE CSV_Importer SHALL not store uploaded CSV files on disk after processing
4. THE AI_Mapper SHALL not log sensitive PII data like emails or phone numbers
5. THE Import_API SHALL require API authentication via bearer token
6. THE CSV_Importer SHALL transmit all data over HTTPS in production

### Requirement 15: Documentation and Developer Experience

**User Story:** As a new developer joining the project, I want clear documentation, so that I can contribute effectively.

#### Acceptance Criteria

1. THE CSV_Importer SHALL include a README with project overview and feature list
2. THE CSV_Importer SHALL document API endpoints with request/response examples
3. THE CSV_Importer SHALL document environment variables and configuration options
4. THE CSV_Importer SHALL include setup instructions for local development
5. THE CSV_Importer SHALL document the AI_Provider selection and configuration process
6. THE CSV_Importer SHALL include troubleshooting guidance for common issues
