# Rovo Test Generator - AI-Powered Test Case Automation (Zephyr Essential Edition)

[![Atlassian Forge](https://img.shields.io/badge/Atlassian-Forge-blue.svg)](https://developer.atlassian.com/platform/forge/)
[![Zephyr Essential](https://img.shields.io/badge/Zephyr-Essential-green.svg)](https://smartbear.com/test-management/zephyr-squad/)
[![AI](https://img.shields.io/badge/AI-Rovo-purple.svg)](https://www.atlassian.com/software/rovo)

An intelligent Forge app that automatically generates comprehensive test cases in Zephyr Essential when Jira user stories are created, using Atlassian Rovo AI for smart test scenario generation.

## ⚡ Zephyr Essential Edition

This version is specifically designed for **Zephyr Essential** (formerly Zephyr Squad). It uses:
- ✅ Jira API Token authentication
- ✅ ZAPI endpoints
- ✅ Jira Test issue types
- ✅ Native Jira linking

**Looking for Zephyr Scale?** Use the standard version instead.

## 🌟 Features

- **Automatic Test Generation**: Triggers when user stories are created in Jira
- **AI-Powered Analysis**: Uses Atlassian Rovo AI to understand requirements and generate relevant test cases
- **Comprehensive Coverage**: Generates positive, negative, and edge case test scenarios
- **Zephyr Integration**: Automatically creates test cases in Zephyr Scale
- **Smart Linking**: Links generated test cases back to the original user story
- **Configurable**: Easy configuration through environment variables

## 📋 Prerequisites

Before you begin, ensure you have:

1. **Atlassian Account** with admin access
2. **Jira Cloud** instance with **Atlassian Rovo** enabled
3. **Zephyr Essential** (Zephyr Squad) installed on your Jira instance
4. **Node.js** v18 or later
5. **Forge CLI** installed globally
6. **Jira API Token** (not Zephyr-specific token)

## 🚀 Installation Steps

### Step 1: Install Forge CLI

```bash
npm install -g @forge/cli
```

Verify installation:
```bash
forge --version
```

### Step 2: Authenticate with Forge

```bash
forge login
```

This will open a browser window for authentication. Follow the prompts to log in.

### Step 3: Extract the Project

```bash
# If you have a zip file
unzip rovo-test-generator.zip

# Navigate to the project directory
cd rovo-test-generator
```

### Step 4: Install Dependencies

```bash
npm install
```

### Step 5: Configure Environment Variables

1. Get your Jira API token from: https://id.atlassian.com/manage-profile/security/api-tokens

2. Set your configuration:
```bash
# Your Jira email address
forge variables set JIRA_EMAIL your-email@company.com

# Your Jira API token
forge variables set JIRA_API_TOKEN ATATT3xFfGF0...

# Your Jira project key (e.g., ZS, PROJ, TEST)
forge variables set JIRA_PROJECT_KEY ZS
```

### Step 6: Verify Variables

```bash
forge variables list
```

You should see your email, token (hidden), and project key.

Verify variables:
```bash
forge variables list
```

### Step 7: Build the App

```bash
npm run build
```

Or directly:
```bash
forge build
```

### Step 8: Deploy to Atlassian

```bash
npm run deploy
```

Or:
```bash
forge deploy
```

This will package and deploy your app to the Atlassian platform.

### Step 9: Install on Your Jira Site

```bash
forge install
```

You'll be prompted to:
1. Select your Jira site
2. Confirm installation

Follow the prompts to complete installation.

### Step 10: Verify Installation

1. Go to your Jira instance
2. Navigate to **Apps > Manage Apps**
3. Look for "Rovo Test Generator" in the list
4. Ensure it's **Enabled**

## 🧪 Testing the Integration

### Create a Test User Story

1. Go to your Jira project
2. Create a new **Story** issue
3. Add details:

```
Summary: User Login Feature

Description:
As a user, I want to log in to the system so that I can access my dashboard.

Acceptance Criteria:
- User can enter username and password
- System validates credentials
- Successful login redirects to dashboard
- Failed login shows error message
- Account locks after 3 failed attempts
```

4. Save the story

### Expected Behavior

Within 1-2 minutes:

1. ✅ Rovo AI agent analyzes the story
2. ✅ Rovo AI generates test cases
3. ✅ Test cases are created in Zephyr Scale
4. ✅ A comment appears on the Jira issue showing created test cases
5. ✅ Test cases are linked to the story

### Check Results

1. **In Jira**: Look for a comment from "Rovo Test Generator" with test case summary
2. **In Zephyr**: Navigate to test cases and find newly created tests with:
   - Positive test cases (✅)
   - Negative test cases (❌)
   - Edge cases (⚡)
   - Label: "rovo-generated"

## 📊 Example Generated Test Cases

For the login story above, Rovo will generate:

**Positive Tests:**
- ✅ Verify successful login with valid credentials
- ✅ Verify remember me functionality
- ✅ Verify redirect after successful login

**Negative Tests:**
- ❌ Verify login fails with invalid username
- ❌ Verify login fails with invalid password
- ❌ Verify error message for empty credentials
- ❌ Verify SQL injection prevention

**Edge Cases:**
- ⚡ Verify account lockout after 3 failed attempts
- ⚡ Verify special characters in password handling
- ⚡ Verify very long username handling

## 🔧 Configuration

### Zephyr Scale Setup

1. **Get API Token:**
   - Go to Zephyr Scale
   - Navigate to Settings > API Access Tokens
   - Create new token
   - Copy and save the token

2. **Get Project Key:**
   - Your project key is visible in Jira (e.g., PROJ-123)
   - Use only the letters (PROJ)

### Atlassian Rovo Setup

1. **Enable Rovo:**
   - Ensure Atlassian Rovo is enabled on your Jira Cloud instance
   - Rovo AI agents should be accessible
   - Check permissions in your Atlassian admin console

2. **Configure Permissions:**
   - The app requires Rovo agent read/write permissions
   - These are automatically requested during installation

## 🛠️ Development Mode

For local development and testing:

```bash
forge tunnel
```

This creates a tunnel to your local development environment.

### View Logs

```bash
forge logs --follow
```

This shows real-time logs from your app.

## 📁 Project Structure

```
rovo-test-generator/
├── manifest.yml              # Forge app configuration
├── package.json             # Dependencies
├── .env                     # Environment variables (gitignored)
├── .env.example             # Environment template
├── src/
│   ├── index.js            # Main entry point
│   ├── resolvers/
│   │   ├── storyAnalyzer.js        # Analyzes Jira stories
│   │   ├── testCaseGenerator.js   # Generates test cases
│   │   └── zephyrIntegration.js   # Zephyr API integration
│   ├── services/
│   │   ├── aiService.js           # Rovo AI service
│   │   └── zephyrAPI.js           # Zephyr API client
│   └── utils/
│       ├── testCaseTemplates.js   # Test case templates
│       └── validators.js          # Validation utilities
└── README.md                # This file
```

## 🔍 Troubleshooting

### Issue: "Rovo AI not configured or unavailable"

**Solution:**
- Ensure Atlassian Rovo is enabled on your Jira instance
- Check Rovo permissions in manifest.yml
- Verify your Atlassian plan includes Rovo AI features
- Redeploy the app: `forge deploy`

### Issue: "Zephyr API token not configured"

**Solution:**
```bash
forge variables set ZEPHYR_API_TOKEN your-token-here
forge deploy
```

### Issue: Test cases not being created

**Check:**
1. View logs: `forge logs --follow`
2. Verify environment variables: `forge variables list`
3. Ensure issue type is "Story"
4. Check Zephyr Scale permissions

### Issue: App not triggering

**Solution:**
1. Verify app is installed: `forge install --upgrade`
2. Check manifest.yml triggers configuration
3. Redeploy: `forge deploy`

### Issue: Permission Errors

**Solution:**
1. Check manifest.yml permissions
2. Ensure you have Jira admin access
3. Verify Zephyr API token has correct permissions

## 📝 Logs and Debugging

### View App Logs

```bash
# Real-time logs
forge logs --follow

# Recent logs
forge logs

# Filter by severity
forge logs --level error
```

### Debug Information

The app logs the following:
- Story analysis details
- AI request/response
- Zephyr API calls
- Test case creation status
- Error messages with stack traces

## 🔄 Updating the App

```bash
# Make your changes, then:
forge build
forge deploy
```

For major changes:
```bash
forge install --upgrade
```

## 🗑️ Uninstalling

```bash
forge uninstall
```

Then select your Jira site when prompted.

## 📚 API Documentation

- **Forge API**: https://developer.atlassian.com/platform/forge/
- **Atlassian Rovo**: https://developer.atlassian.com/platform/rovo/
- **Zephyr Scale API**: https://support.smartbear.com/zephyr-scale-cloud/api-docs/

## ⚙️ Advanced Configuration

### Custom Folder Structure

Set a custom folder path in Zephyr:

```bash
forge variables set ZEPHYR_FOLDER_PATH "/My Custom/Folder Path"
```

### Modify Test Generation Logic

Edit `src/services/aiService.js` to customize the AI prompt and test case generation.

### Change Trigger Conditions

Edit `manifest.yml` to modify when the app triggers:

```yaml
trigger:
  - key: issue-created-trigger
    function: resolver
    events:
      - avi:jira:created:issue
      # Add more events as needed
```

## 🔐 Security Considerations

- **Never commit `.env` file** to version control
- **Rotate API tokens** regularly
- **Use least privilege** for API tokens
- **Review generated test cases** before execution
- **Monitor app usage** through logs

## 📊 Monitoring

Track app performance:

```bash
# View deployment status
forge deploy --no-verify

# Check app status
forge install --list
```

## 🤝 Support

If you encounter issues:

1. Check logs: `forge logs --follow`
2. Review troubleshooting section
3. Check Atlassian developer forums
4. Review Zephyr Scale documentation

## 📄 License

MIT License - See LICENSE file for details

## 🎉 Success Checklist

- [ ] Forge CLI installed
- [ ] Project extracted
- [ ] Dependencies installed
- [ ] Environment variables configured
- [ ] App built successfully
- [ ] App deployed
- [ ] App installed on Jira
- [ ] Test story created
- [ ] Test cases generated in Zephyr
- [ ] Comment appears on Jira issue

## 🚀 Next Steps

After successful installation:

1. Create user stories and watch the magic happen
2. Customize AI prompts for your domain
3. Add more test case patterns
4. Implement duplicate detection
5. Add impact analysis features
6. Create dashboard for metrics

---

**Made with ❤️ using Atlassian Forge, Zephyr Scale, and Atlassian Rovo AI**
