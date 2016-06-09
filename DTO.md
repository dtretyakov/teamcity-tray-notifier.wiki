# Build notification
```json
{
  "type": "build",
  "build": {
    "status": "started",
    "number": "166",
    "buildName": "TFVC Project :: Build",
    "agentName": "UNIT-789",
    "personal": false,
    "elapsedTime": 5141,
    "estimateTime": 4004,
    "overTime": 124,
    "url": "https://tctretyakovarm.localtunnel.me/viewLog.html?buildId=410&buildTypeId=TfvcProject_Build",
    "tests": {
      "passed": 123,
      "failed": 3,
      "muted": 1
    },
    "compilationError": ""
  }
}
```

# Test notification
```json
{
  "type": "test",
  "test": {
    "state": "muted",
    "testName": "TfsJavaTestConnectionSupportTest.test_connectToUnsupportedTfsServer(V14)",
    "user": "dtretyakov",
    "url": ""
  }
}
```

# Investigation
```json
{
  "type": "investigation",
  "investigation": {
    "tests": [ { 
      "testName": "TfsJavaTestConnectionSupportTest.test_connectToUnsupportedTfsServer(V14)",
      "summary": "Invalid assertion result" 
    } ],
    "buildProblems": [
      { "buildName": "TeamCity :: Hajipur-9.1.x", "summary": "Compilation error: java" }
    ],
    "user": "dtretyakov",
    "assignee": "p.sher",
    "url": ""
  }
}
```

# Labeling
```json
{
  "type": "label",
  "label": {
    "root": "Root name",
    "message": "Failed to create label",
    "buildName": "TFVC Project :: Build",
    "url": ""
  }
}
```