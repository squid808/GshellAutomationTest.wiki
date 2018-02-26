# <a name="topofpage"></a>SetAndroidDevicePolicyConfig-GAndroidEnterpriseV1Enterprises
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Sets the Android Device Policy config resource.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

### WithBody (Default)
```
SetAndroidDevicePolicyConfig-GAndroidEnterpriseV1Enterprises [-EnterpriseId] <String>
 [-Body] <AndroidDevicePolicyConfig> [-StandardQueryParams <AndroidEnterpriseStandardQueryParameters>]
 [[-TargetUserEmail] <String>] [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
SetAndroidDevicePolicyConfig-GAndroidEnterpriseV1Enterprises [-EnterpriseId] <String> [-Kind <String>]
 [-State <String>] [-StandardQueryParams <AndroidEnterpriseStandardQueryParameters>]
 [[-TargetUserEmail] <String>] [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Sets the Android Device Policy config resource.
EMM may use this method to enable or disable Android Device Policy support for the specified enterprise.
To learn more about managing devices and apps with Android Device Policy, see the Android Management API.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> SetAndroidDevicePolicyConfig-GAndroidEnterpriseV1Enterprises -EnterpriseId $SomeEnterpriseIdStringObj -Body (New-GAndroidEnterpriseAndroidDevicePolicyConfigObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> SetAndroidDevicePolicyConfig-GAndroidEnterpriseV1Enterprises -EnterpriseId $SomeEnterpriseIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -Body
An object of type Google.Apis.AndroidEnterprise.v1.Data.AndroidDevicePolicyConfig

```yaml
Type: AndroidDevicePolicyConfig
Parameter Sets: WithBody
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -EnterpriseId
The ID of the enterprise.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -GAuthId
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Kind
Identifies what kind of resource this is.
Value: the fixed string 'androidenterprise#androidDevicePolicyConfig'.

```yaml
Type: String
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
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

### -State
The state of Android Device Policy.
'enabled' indicates that Android Device Policy is enabled for the enterprise and the EMM is allowed to manage devices with Android Device Policy, while 'disabled' means that it cannot.

```yaml
Type: String
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -TargetUserEmail
The email account to be targeted by the service account.

```yaml
Type: String
Parameter Sets: (All)
Aliases: ServiceAccountTarget

Required: False
Position: 3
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

### Google.Apis.AndroidEnterprise.v1.Data.AndroidDevicePolicyConfig
An object of type Google.Apis.AndroidEnterprise.v1.Data.AndroidDevicePolicyConfig

### System.String
The ID of the enterprise.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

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
[[PullNotificationSet-GAndroidEnterpriseV1Enterprises]]  
[[SendTestPushNotification-GAndroidEnterpriseV1Enterprises]]  
[[SetAccount-GAndroidEnterpriseV1Enterprises]]  
[[SetStoreLayout-GAndroidEnterpriseV1Enterprises]]  
[[Unenroll-GAndroidEnterpriseV1Enterprises]]

<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>



