# zip-export Specification

## Purpose
TBD - created by archiving change frontier2-multi-file-projects. Update Purpose after archive.
## Requirements
### Requirement: ZIP Export endpoint
The backend FastAPI application SHALL expose a `POST /export-zip` endpoint that packages a given map of filenames and code contents into a zip archive and returns the binary stream.

#### Scenario: Requesting ZIP download
- **WHEN** the frontend makes a POST request to `/export-zip` with a JSON body containing a list of files (`Record<string, string>`) and the desired project name
- **THEN** the backend returns a `application/zip` binary stream containing the zipped files.

### Requirement: Download project action
The client interface SHALL provide a "Download Project" button in the workspace header, which is enabled once generation completes and triggers the ZIP export of all generated files.

#### Scenario: Downloading the project
- **WHEN** the user clicks the "Download Project" button
- **THEN** the system triggers a browser file download for the `.zip` archive containing the generated files.

