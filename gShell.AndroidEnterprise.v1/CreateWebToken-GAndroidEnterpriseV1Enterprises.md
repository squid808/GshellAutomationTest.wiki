# <a name="topofpage"></a>CreateWebToken-GAndroidEnterpriseV1Enterprises
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Returns a unique token to access an embeddable UI.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

### WithBody (Default)
```
CreateWebToken-GAndroidEnterpriseV1Enterprises [-EnterpriseId] <String> [-Body] <AdministratorWebTokenSpec>
 [-StandardQueryParams <AndroidEnterpriseStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
CreateWebToken-GAndroidEnterpriseV1Enterprises [-EnterpriseId] <String> [-Kind <String>] [-Parent <String>]
 [-Permission <System.Collections.Generic.IList`1[System.String]>]
 [-StandardQueryParams <AndroidEnterpriseStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Returns a unique token to access an embeddable UI.
To generate a web UI, pass the generated token into the managed Google Play javascript API.
Each token may only be used to start one UI session.
See the javascript API documentation for further information.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> CreateWebToken-GAndroidEnterpriseV1Enterprises -EnterpriseId $SomeEnterpriseIdStringObj -Body (New-GAndroidEnterpriseAdministratorWebTokenSpecObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> CreateWebToken-GAndroidEnterpriseV1Enterprises -EnterpriseId $SomeEnterpriseIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -Body
An object of type Google.Apis.AndroidEnterprise.v1.Data.AdministratorWebTokenSpec

```yaml
Type: AdministratorWebTokenSpec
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
Value: the fixed string 'androidenterprise#administratorWebTokenSpec'.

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

### -Parent
The URI of the parent frame hosting the iframe.
To prevent XSS, the iframe may not be hosted at other URIs.
This URI must be https.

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

### -Permission
The list of permissions the admin is granted within the iframe.
The admin will only be allowed to view an iframe if they have all of the permissions associated with it.
The only valid value is 'approveApps' that will allow the admin to access the iframe in 'approve' mode.

```yaml
Type: System.Collections.Generic.IList`1[System.String]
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

### Google.Apis.AndroidEnterprise.v1.Data.AdministratorWebTokenSpec
An object of type Google.Apis.AndroidEnterprise.v1.Data.AdministratorWebTokenSpec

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
[[SetAndroidDevicePolicyConfig-GAndroidEnterpriseV1Enterprises]]  
[[SetStoreLayout-GAndroidEnterpriseV1Enterprises]]  
[[Unenroll-GAndroidEnterpriseV1Enterprises]]

<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>



