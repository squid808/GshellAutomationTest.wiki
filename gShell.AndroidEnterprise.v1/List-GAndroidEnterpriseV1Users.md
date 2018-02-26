# <a name="topofpage"></a>List-GAndroidEnterpriseV1Users
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Looks up a user by primary email address.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

```
List-GAndroidEnterpriseV1Users [-EnterpriseId] <String> [-Email] <String>
 [-StandardQueryParams <AndroidEnterpriseStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Looks up a user by primary email address.
This is only supported for Google-managed users.
Lookup of the id is not needed for EMM-managed users because the id is already returned in the result of the Users.insert call.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> List-GAndroidEnterpriseV1Users -EnterpriseId $SomeEnterpriseIdStringObj -Email $SomeEmailStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -Email
The exact primary email address of the user to look up.

```yaml
Type: String
Parameter Sets: (All)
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

### System.String
The exact primary email address of the user to look up.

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

[[Delete-GAndroidEnterpriseV1Users]]  
[[GenerateAuthenticationToken-GAndroidEnterpriseV1Users]]  
[[GenerateToken-GAndroidEnterpriseV1Users]]  
[[GetAvailableProductSet-GAndroidEnterpriseV1Users]]  
[[Get-GAndroidEnterpriseV1Users]]  
[[Insert-GAndroidEnterpriseV1Users]]  
[[Patch-GAndroidEnterpriseV1Users]]  
[[RevokeDeviceAccess-GAndroidEnterpriseV1Users]]  
[[RevokeToken-GAndroidEnterpriseV1Users]]  
[[SetAvailableProductSet-GAndroidEnterpriseV1Users]]  
[[Update-GAndroidEnterpriseV1Users]]

<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>



