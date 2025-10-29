# ⚽ Manchester United — Live Scores (AWS Serverless Demo)

**Overview**  
This is a small portfolio project demonstrating a serverless architecture on AWS that fetches and displays Manchester United match results.

**Architecture**
- **Frontend**: Static website hosted on Amazon S3 (`index.html`, `style.css`)
- **API**: Amazon API Gateway (HTTP API) with route `GET /scores`
- **Compute**: AWS Lambda
  - `FetchFootballScores` — pulls data from TheSportsDB public API and writes to DynamoDB
  - `GetFootballScores` — reads DynamoDB and returns JSON to frontend
- **Database**: Amazon DynamoDB (table `LiveScores`)
- **Scheduler**: Amazon EventBridge rule (e.g. `rate(5 minutes)`) to run `FetchFootballScores`

**Files**
- `index.html` — static frontend that calls the API and displays scores
- `style.css` — frontend styles
- `lambda/fetch_scores_lambda.py` — writer Lambda (fetches from TheSportsDB & writes to DynamoDB)
- `lambda/get_scores_lambda.py` — reader Lambda (scans table, normalises keys, returns JSON)
- `infra-notes.md` — short deployment notes & cleanup steps

**How to run (short)**
1. Create DynamoDB table named `LiveScores` with primary partition key `matchId` (String).
2. Deploy `FetchFootballScores` Lambda (writer). Give it permission to write to DynamoDB.
3. Deploy `GetFootballScores` Lambda (reader). Give it permission to read (Scan) the DynamoDB table.
4. Create an HTTP API in API Gateway, add route `GET /scores`, and integrate with `GetFootballScores`. Enable CORS (or ensure reader Lambda returns `Access-Control-Allow-Origin: *`).
5. Host `index.html` and `style.css` on an S3 bucket configured with Static Website Hosting.
6. (Optional) Add EventBridge scheduled rule to trigger the writer Lambda every 5 minutes.

**Notes**
- Region used during development: `eu-west-2 (London)`
- All code is designed to run within the AWS Free Tier when used responsibly.
- Cleanup: delete EventBridge rule, Lambda functions, DynamoDB table, API Gateway, and S3 bucket to avoid charges.

**Contact / Author**
*Hadi Kahin* — Cloud Engineer, Solutions Architect
