# <a name="topofpage"></a>GetAuthorizedKeysView-GCloudUserAccountsVm_betaLinux
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Returns a list of authorized public keys for a specific user account.  
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

```
GetAuthorizedKeysView-GCloudUserAccountsVm_betaLinux [-Project] <String> [-Zone] <String> [-User] <String>
 [-Instance] <String> [[-Login] <Boolean>] [-StandardQueryParams <CloudUserAccountsStandardQueryParameters>]
 [[-TargetUserEmail] <String>] [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Returns a list of authorized public keys for a specific user account.  
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> GetAuthorizedKeysView-GCloudUserAccountsVm_betaLinux -Project $SomeProjectStringObj -Zone $SomeZoneStringObj -User $SomeUserStringObj -Instance $SomeInstanceStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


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

### -Instance
The fully-qualified URL of the virtual machine requesting the view.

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

### -Login
Whether the view was requested as part of a user-initiated login.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Project
Project ID for this request.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 3
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -StandardQueryParams
The standard query parameters for this Api, created with New-GCloudUserAccountsStandardQueryParameters or by creating a new object of type gShell.CloudUserAccounts.vm_beta.CloudUserAccountsStandardQueryParameters

```yaml
Type: CloudUserAccountsStandardQueryParameters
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
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -User
The user account for which you want to get a list of authorized public keys.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 5
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Zone
Name of the zone for this request.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 6
Default value: None
Accept pipeline input: True (ByPropertyName)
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
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
The fully-qualified URL of the virtual machine requesting the view.

### System.Boolean
Whether the view was requested as part of a user-initiated login.

### System.String
Project ID for this request.

### System.String
The email account to be targeted by the service account.

### System.String
The user account for which you want to get a list of authorized public keys.

### System.String
Name of the zone for this request.  
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[GetLinuxAccountViews-GCloudUserAccountsVm_betaLinux]]

<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>



