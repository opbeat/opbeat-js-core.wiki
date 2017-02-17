## Capturing interactions

```javascript
    {
      orgId: '<organizationId>',
      appId: '<appId>',
      performance:{
          captureInteractions:true
      }
    }
```

## Capturing page load metrics


```javascript
    {
      orgId: '<organizationId>',
      appId: '<appId>',
      performance:{
          capturePageLoad:true
      }
    }
```


## Sending verbose debug data


```javascript
    {
      orgId: '<organizationId>',
      appId: '<appId>',
      performance:{
          sendVerboseDebugInfo: true
      }
    }
```

## Disabling during development

```javascript
var appId = isProd ? '<app-id>' : undefined
var orgId = isProd ? '<org-id>' : undefined
$opbeatProvider.config({appId,orgId})
```