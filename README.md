# Oncobot Scheduler - Azure Function App

A timer-triggered Azure Function that periodically hits an API endpoint to trigger expert reminder jobs. This replaces the previous continuous polling script with a serverless, scalable solution.

## Features

- **Timer-triggered execution**: Runs automatically every hour using Azure Functions timer trigger
- **Robust error handling**: Includes retry logic and comprehensive logging
- **Health monitoring**: Built-in health check endpoint for monitoring
- **Manual trigger**: HTTP endpoint for testing and manual execution
- **Environment-based configuration**: Easy configuration through environment variables
- **Cost-effective**: Serverless execution means you only pay for what you use

## Architecture

The function app consists of three main components:

1. **Timer Trigger Function** (`schedule_trigger`): Executes every hour to hit the schedule endpoint
2. **Health Check Endpoint** (`/api/health`): Provides health status for monitoring
3. **Manual Trigger Endpoint** (`/api/trigger`): Allows manual execution for testing

## Configuration

The following environment variables can be configured:

- `SCHEDULE_ENDPOINT`: The URL of the endpoint to trigger (default: your current endpoint)
- `MAX_RETRIES`: Number of retry attempts on failure (default: 3)
- `RETRY_DELAY_SECONDS`: Delay between retry attempts in seconds (default: 5)

## Local Development

### Prerequisites

1. **Azure Functions Core Tools**: Install from [here](https://docs.microsoft.com/en-us/azure/azure-functions/functions-run-local)
2. **Python 3.8+**: Ensure Python is installed and in your PATH
3. **Azure CLI** (optional): For deployment from command line

### Setup

1. Clone and navigate to the repository:
```bash
cd oncobot-scheduler
```

2. Create a Python virtual environment:
```bash
python -m venv .venv
.venv\Scripts\Activate.ps1  # On Windows PowerShell
# or
# source .venv/bin/activate  # On Linux/Mac
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Update `local.settings.json` with your configuration if needed.

### Running Locally

Start the Azure Functions runtime:
```bash
func start
```

The function will be available at:
- Timer function: Runs automatically every hour
- Health check: `http://localhost:7071/api/health`
- Manual trigger: `http://localhost:7071/api/trigger` (POST)

### Testing

Test the manual trigger endpoint:
```bash
# Using PowerShell
Invoke-RestMethod -Uri "http://localhost:7071/api/trigger" -Method Post

# Using curl
curl -X POST http://localhost:7071/api/trigger
```

## Azure Deployment

### Method 1: Deploy via VS Code

1. Install the Azure Functions extension for VS Code
2. Sign in to your Azure account
3. Right-click on the project folder and select "Deploy to Function App"
4. Follow the prompts to create a new Function App or deploy to an existing one

### Method 2: Deploy via Azure CLI

1. Login to Azure:
```bash
az login
```

2. Create a resource group (if needed):
```bash
az group create --name oncobot-rg --location "Canada Central"
```

3. Create a storage account:
```bash
az storage account create --name oncobotschedulerstorage --location "Canada Central" --resource-group oncobot-rg --sku Standard_LRS
```

4. Create the Function App:
```bash
az functionapp create --resource-group oncobot-rg --consumption-plan-location "Canada Central" --runtime python --runtime-version 3.11 --functions-version 4 --name oncobot-scheduler-app --storage-account oncobotschedulerstorage
```

5. Deploy the code:
```bash
func azure functionapp publish oncobot-scheduler-app
```

### Method 3: Deploy via Azure Portal

1. Go to the Azure Portal
2. Create a new Function App with the following settings:
   - Runtime: Python
   - Version: 3.11
   - Region: Canada Central (or your preferred region)
3. Once created, use the "Deployment Center" to connect to your GitHub repository

### Post-Deployment Configuration

After deployment, configure the application settings in the Azure Portal:

1. Go to your Function App in the Azure Portal
2. Navigate to "Configuration" under "Settings"
3. Add the following application settings:
   - `SCHEDULE_ENDPOINT`: Your schedule endpoint URL
   - `MAX_RETRIES`: 3
   - `RETRY_DELAY_SECONDS`: 5

## Monitoring

### Azure Application Insights

The function app is configured to use Application Insights for monitoring. You can:

1. View execution logs and performance metrics
2. Set up alerts for failures
3. Monitor the health check endpoint

### Health Check

Monitor the health of your function using the health endpoint:
```
GET https://your-function-app.azurewebsites.net/api/health
```

### Function Execution

Monitor timer executions in the Azure Portal:
1. Go to your Function App
2. Select "Functions" from the menu
3. Click on "schedule_trigger" to view execution history and logs

## Timer Schedule Configuration

The current schedule is set to run every hour (`"0 0 * * * *"`). To modify the schedule:

1. Edit the `@app.timer_trigger` decorator in `function_app.py`
2. Use CRON expressions (format: `{second} {minute} {hour} {day} {month} {day-of-week}`)

Common schedules:
- Every 30 minutes: `"0 */30 * * * *"`
- Every 15 minutes: `"0 */15 * * * *"`
- Every 6 hours: `"0 0 */6 * * *"`
- Daily at 9 AM: `"0 0 9 * * *"`

## Troubleshooting

### Common Issues

1. **Function not triggering**: Check the timer schedule and Function App status
2. **HTTP errors**: Verify the `SCHEDULE_ENDPOINT` configuration
3. **Timeout errors**: The function timeout is set to 10 minutes in `host.json`

### Logs

View logs in the Azure Portal:
1. Function App → Functions → schedule_trigger → Monitor
2. Or use Application Insights for detailed telemetry

### Local Debugging

Use VS Code with the Azure Functions extension for local debugging:
1. Set breakpoints in your code
2. Press F5 to start debugging
3. The function will run locally with full debugging support

## Cost Optimization

- The Function App uses consumption plan pricing (pay per execution)
- Typical costs are minimal for hourly executions
- Consider using a Premium plan for consistent performance if needed

## Migration Notes

This Azure Function App replaces the original `scheduler.py` script with the following improvements:

- ✅ Serverless execution (no need for always-on infrastructure)
- ✅ Built-in monitoring and alerting
- ✅ Automatic scaling and availability
- ✅ Better error handling and retry logic
- ✅ Health monitoring capabilities
- ✅ Manual trigger option for testing

The original `scheduler.py` can be kept as a backup or for local development/testing purposes.