# <a name="topofpage"></a>PullNotificationSet-GAndroidEnterpriseV1Enterprises
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Pulls and returns a notification set for the enterprises associated with the service account authenticated for the request.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

```
PullNotificationSet-GAndroidEnterpriseV1Enterprises [[-RequestMode] <RequestModeEnum>]
 [-StandardQueryParams <AndroidEnterpriseStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Pulls and returns a notification set for the enterprises associated with the service account authenticated for the request.
The notification set may be empty if no notification are pending.

A notification set returned needs to be acknowledged within 20 seconds by calling Enterprises.AcknowledgeNotificationSet, unless the notification set is empty.

Notifications that are not acknowledged within the 20 seconds will eventually be included again in the response to another PullNotificationSet request, and those that are never acknowledged will ultimately be deleted according to the Google Cloud Platform Pub/Sub system policy.

Multiple requests might be performed concurrently to retrieve notifications, in which case the pending notifications (if any) will be split among each caller, if any are pending.

If no notifications are present, an empty notification list is returned.
Subsequent requests may return more notifications once they become available.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> PullNotificationSet-GAndroidEnterpriseV1Enterprises
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -GAuthId
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 0
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -RequestMode
The request mode for pulling notifications.

Specifying waitForNotifications will cause the request to block and wait until one or more notifications are present, or return an empty notification list if no notifications are present after some time.

Speciying returnImmediately will cause the request to immediately return the pending notifications, or an empty list if no notifications are present.

If omitted, defaults to waitForNotifications.

```yaml
Type: RequestModeEnum
Parameter Sets: (All)
Aliases:
Accepted values: ReturnImmediately, WaitForNotifications

Required: False
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -StandardQueryParams
The standard query parameters for this Api, created with New-GAndroidEnterpriseStandardQueryParameters or by creating a new object of type gShell.AndroidEnterprise.v1.AndroidEnterpriseStandardQueryParameters

```yaml
Type: AndroidEnterpriseStandardQueryParameters
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -TargetUserEmail
The email account to be targeted by the service account.

```yaml
Type: String
Parameter Sets: (All)
Aliases: ServiceAccountTarget

Required: False
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable.
For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### Google.Apis.AndroidEnterprise.v1.EnterprisesResource.PullNotificationSetRequest.RequestModeEnum
The request mode for pulling notifications.

Specifying waitForNotifications will cause the request to block and wait until one or more notifications are present, or return an empty notification list if no notifications are present after some time.

Speciying returnImmediately will cause the request to immediately return the pending notifications, or an empty list if no notifications are present.

If omitted, defaults to waitForNotifications.

### System.String
The email account to be targeted by the service account.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[AcknowledgeNotificationSet-GAndroidEnterpriseV1Enterprises]]  
[[CompleteSignup-GAndroidEnterpriseV1Enterprises]]  
[[CreateWebToken-GAndroidEnterpriseV1Enterprises]]  
[[Delete-GAndroidEnterpriseV1Enterprises]]  
[[Enroll-GAndroidEnterpriseV1Enterprises]]  
[[GenerateSignupUrl-GAndroidEnterpriseV1Enterprises]]  
[[GetAndroidDevicePolicyConfig-GAndroidEnterpriseV1Enterprises]]  
[[Get-GAndroidEnterpriseV1Enterprises]]  
[[GetServiceAccount-GAndroidEnterpriseV1Enterprises]]  
[[GetStoreLayout-GAndroidEnterpriseV1Enterprises]]  
[[Insert-GAndroidEnterpriseV1Enterprises]]  
[[List-GAndroidEnterpriseV1Enterprises]]  
[[SendTestPushNotification-GAndroidEnterpriseV1Enterprises]]  
[[SetAccount-GAndroidEnterpriseV1Enterprises]]  
[[SetAndroidDevicePolicyConfig-GAndroidEnterpriseV1Enterprises]]  
[[SetStoreLayout-GAndroidEnterpriseV1Enterprises]]  
[[Unenroll-GAndroidEnterpriseV1Enterprises]]

<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>



