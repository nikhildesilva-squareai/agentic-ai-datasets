# Project 13: Code Reviewer Agent - Data Dictionary

## Field Descriptions

- **submission_id**: Unique code submission identifier
- **language**: Programming language (python, javascript, java, cpp, c)
- **lines_of_code**: Code length
- **is_vulnerable**: Boolean indicating security vulnerabilities
- **vulnerabilities_found**: List of detected vulnerabilities
- **vulnerability_count**: Number of vulnerabilities
- **severity_scores**: Severity for each vulnerability type (0-1)
- **code_quality_score**: Overall code quality (0-1)
- **reviewer_confidence**: Confidence in review (0-1)
- **time_to_review_minutes**: Time spent reviewing

## Signal

- 45% of submissions contain vulnerabilities
- Common vulnerabilities: SQL injection, buffer overflow, hardcoded credentials
- Vulnerability severity correlates with impact score
- Review time increases with code complexity and vulnerability count
