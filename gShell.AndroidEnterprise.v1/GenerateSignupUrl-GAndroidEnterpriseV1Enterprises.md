# <a name="topofpage"></a>GenerateSignupUrl-GAndroidEnterpriseV1Enterprises
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Generates a sign-up URL.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

```
GenerateSignupUrl-GAndroidEnterpriseV1Enterprises [[-CallbackUrl] <String>]
 [-StandardQueryParams <AndroidEnterpriseStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Generates a sign-up URL.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> GenerateSignupUrl-GAndroidEnterpriseV1Enterprises
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -CallbackUrl
The callback URL to which the Admin will be redirected after successfully creating an enterprise.
Before redirecting there the system will add a single query parameter to this URL named 'enterpriseToken' which will contain an opaque token to be used for the CompleteSignup request.

Beware that this means that the URL will be parsed, the parameter added and then a new URL formatted, i.e.
there may be some minor formatting changes and, more importantly, the URL must be well-formed so that it can be parsed.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 0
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
Position: 1
Default value: None
Accept pipeline input: False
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
The callback URL to which the Admin will be redirected after successfully creating an enterprise.
Before redirecting there the system will add a single query parameter to this URL named 'enterpriseToken' which will contain an opaque token to be used for the CompleteSignup request.

Beware that this means that the URL will be parsed, the parameter added and then a new URL formatted, i.e.
there may be some minor formatting changes and, more importantly, the URL must be well-formed so that it can be parsed.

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
[[GetAndroidDevicePolicyConfig-GAndroidEnterpriseV1Enterprises]]  
[[Get-GAndroidEnterpriseV1Enterprises]]  
[[GetServiceAccount-GAndroidEnterpriseV1Enterprises]]  
[[GetStoreLayout-GAndroidEnterpriseV1Enterprises]]  
[[Insert-GAndroidEnterpriseV1Enterprises]]  
[[List-GAndroidEnterpriseV1Enterprises]]  
[[PullNotificationSet-GAndroidEnterpriseV1Enterprises]]  
[[SendTestPushNotification-GAndroidEnterpriseV1Enterprises]]  
[[SetAccount-GAndroidEnterpriseV1Enterprises]]  
[[SetAndroidDevicePolicyConfig-GAndroidEnterpriseV1Enterprises]]  
[[SetStoreLayout-GAndroidEnterpriseV1Enterprises]]  
[[Unenroll-GAndroidEnterpriseV1Enterprises]]

<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>



