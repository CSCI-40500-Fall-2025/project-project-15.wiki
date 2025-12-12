# Enhanced Machine Learning

## Task Number

**Task #1** — Take action on behalf of the user based on ML output

## Enhanced Learning Component: "Auto-Enrichment + Write-Back"

### What It Does

The enhanced ML component generates structured project metadata (tags, category, tech stack, project type) from commit history and project structure. The system then **automatically takes action** by:

1. **Persisting ML output to production database** — Saves generated metadata to `project_metadata.json`
2. **Auto-committing changes** — Automatically commits README and metadata files to git
3. **Embedding metadata in README** — Makes ML output visible in the generated README
4. **Tracking metrics** — Records generation success rate, latency, and usage statistics

### How It Works

1. **Metadata Generation**: When the README automation runs, the ML component analyzes:
   - Recent commit messages (last 20 commits)
   - Project file structure and extensions
   - Existing project context

2. **Structured Output**: The ML model (GPT-4) generates JSON metadata with:
   - **Tags**: 3-5 relevant project tags (e.g., "automation", "readme", "ai")
   - **Category**: Project category (web-app, cli-tool, library, automation, devops, etc.)
   - **Project Type**: Brief description (e.g., "README automation tool")
   - **Tech Stack**: List of technologies (e.g., ["Python", "GitHub Actions", "OpenAI"])
   - **Primary Language**: Main programming language
   - **Description**: One-sentence project description

3. **Action Taking**: The system automatically:
   - Writes metadata to `project_metadata.json` (persistent storage)
   - Updates README.md with a metadata section
   - Commits both files to git with a descriptive commit message
   - Tracks generation metrics in `ml_metrics.json`

4. **Visibility**: The metadata is visible in:
   - The generated README.md file (metadata section)
   - The `project_metadata.json` file (structured data)
   - GitHub Pages demo (if metadata file is available)

### Why It Improves User Experience

- **Zero Manual Work**: Users don't need to manually tag, categorize, or describe their project
- **Consistency**: All projects get standardized metadata format
- **Discoverability**: Tags and categories make projects easier to search and browse
- **Automation**: Changes are automatically committed, reducing friction
- **Transparency**: Users can see what the AI generated and when

## How This Differs from Previous Deliverable

### Previous Deliverable
- ML component only generated README text content
- Output was displayed but not persisted in structured format
- No automatic actions taken based on ML output
- Performance assessment was self-assessment (subjective)
- ML output was not integrated into product state

### This Deliverable
- **ML generates structured metadata** (JSON format) in addition to README content
- **ML output is persisted** to `project_metadata.json` (production database equivalent)
- **Automatic actions taken**: System auto-commits changes to git
- **Integrated into product flow**: Metadata becomes part of the project's state
- **Automated metrics tracking**: Success rate, latency, and usage tracked automatically
- **Visible in deployed app**: Metadata shown in README and GitHub Pages

## Integration Details

### Data Model

The metadata is stored in `project_metadata.json` with the following structure:

```json
{
  "tags": ["automation", "readme", "ai"],
  "category": "automation",
  "project_type": "README automation tool",
  "tech_stack": ["Python", "GitHub Actions", "OpenAI"],
  "primary_language": "Python",
  "description": "Auto-generates README from commit history",
  "last_updated": "2025-11-19T13:00:00Z",
  "ml_model": "gpt-4",
  "ml_status": "success",
  "generation_history": [...]
}
```

### Backend Flow

**Pattern**: Synchronous with fallback (fast to build, production-ready)

1. User triggers README generation (via GitHub Actions or local run)
2. System generates README content (existing functionality)
3. **NEW**: System generates structured metadata using ML
4. **NEW**: System saves metadata to `project_metadata.json`
5. **NEW**: System updates README with metadata section
6. **NEW**: System auto-commits both files to git
7. **NEW**: System tracks metrics (success rate, latency)

### Code Structure

- **`generate_project_metadata()`**: Generates structured metadata from commits and file structure
- **`save_metadata()`**: Persists metadata to JSON file with generation history
- **`auto_commit_changes()`**: Commits README and metadata files to git
- **`track_metrics()`**: Records ML generation statistics

### UI Integration

- **README.md**: Contains a "Project Metadata (AI-Generated)" section showing tags, category, tech stack, etc.
- **GitHub Pages**: JavaScript fetches and displays metadata from `project_metadata.json`
- **Git History**: Auto-commits show what metadata was generated and when

## New Challenges Encountered

1. **Reliability**: ML can output malformed JSON
   - **Solution**: Strict JSON parsing with fallback to default metadata, error handling

2. **Latency**: ML API calls add delay to README generation
   - **Solution**: Metadata generation runs in parallel with README generation, latency tracked

3. **Rate Limits/Cost**: Multiple ML calls per run
   - **Solution**: Single metadata generation per run, cached results in metadata file

4. **Safety/Quality Control**: Generic or irrelevant metadata
   - **Solution**: Prompt engineering with specific constraints, validation rules, fallback values

5. **Git Integration**: Auto-committing in CI environments
   - **Solution**: `AUTO_COMMIT` environment variable to control behavior, disabled by default in CI

6. **Structured Output**: Ensuring consistent JSON format
   - **Solution**: Lower temperature (0.3) for more consistent output, JSON-only prompts, parsing with fallbacks

## Automated Production Metrics

The system tracks the following metrics automatically in `ml_metrics.json`:

- **Total Generations**: Number of times metadata was generated
- **Successful Generations**: Count of successful ML generations
- **Failed Generations**: Count of failed generations
- **Average Latency**: Average ML API call latency in milliseconds
- **Last Updated**: Timestamp of last metric update

These metrics are computed from production data and updated after each generation run.

### Example Metrics

```json
{
  "total_generations": 15,
  "successful_generations": 14,
  "failed_generations": 1,
  "avg_latency_ms": 1250,
  "last_updated": "2025-11-19T13:00:00Z"
}
```

## Evidence

### Code References

- **Metadata Generation**: `prototype.py` lines 233-310 (`generate_project_metadata()`)
- **Metadata Persistence**: `prototype.py` lines 312-360 (`save_metadata()`)
- **Auto-Commit Action**: `prototype.py` lines 362-395 (`auto_commit_changes()`)
- **Metrics Tracking**: `prototype.py` lines 397-430 (`track_metrics()`)
- **Integration Point**: `prototype.py` lines 275-320 (main execution flow)

### Files Created/Modified

- `project_metadata.json` — Stores generated metadata and generation history
- `ml_metrics.json` — Tracks ML generation statistics
- `README.md` — Updated to include metadata section
- `docs/index.html` — Updated to display metadata in GitHub Pages

### Example Output

**Generated Metadata**:
```json
{
  "tags": ["automation", "readme", "ai", "github-actions"],
  "category": "automation",
  "project_type": "README automation tool with AI",
  "tech_stack": ["Python", "GitHub Actions", "OpenAI API"],
  "primary_language": "Python",
  "description": "Automatically generates and updates README files from git commit history using AI"
}
```

**Auto-Commit Message**:
```
docs: auto-update README and project metadata via ML

- Generated metadata: automation project
- Tags: automation, readme, ai
- ML Status: success
```

## Submission Checklist

- ✅ ML output causes a real product action (DB write-back to `project_metadata.json`)
- ✅ Visible in deployed UI (README.md and GitHub Pages)
- ✅ Wiki includes: task number, component description, difference vs previous, integration + challenges
- ✅ Automated metrics tracking implemented
- ✅ Auto-commit functionality working

## Wiki Page URL

https://github.com/CSCI-40500-Fall-2025/project-project-15/wiki/Enhanced-Machine-Learning
