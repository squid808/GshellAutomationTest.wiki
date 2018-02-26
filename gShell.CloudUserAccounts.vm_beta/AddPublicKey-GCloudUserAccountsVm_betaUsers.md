# <a name="topofpage"></a>AddPublicKey-GCloudUserAccountsVm_betaUsers
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Adds a public key to the specified User resource with the data included in the request.  
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

### WithBody (Default)
```
AddPublicKey-GCloudUserAccountsVm_betaUsers [-Project] <String> [-User] <String> [-Body] <PublicKey>
 [-StandardQueryParams <CloudUserAccountsStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
AddPublicKey-GCloudUserAccountsVm_betaUsers [-Project] <String> [-User] <String> [-CreationTimestamp <String>]
 [-Description <String>] [-ExpirationTimestamp <String>] [-Fingerprint <String>] [-Key <String>]
 [-StandardQueryParams <CloudUserAccountsStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Adds a public key to the specified User resource with the data included in the request.  
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> AddPublicKey-GCloudUserAccountsVm_betaUsers -Project $SomeProjectStringObj -User $SomeUserStringObj -Body (New-GCloudUserAccountsPublicKeyObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> AddPublicKey-GCloudUserAccountsVm_betaUsers -Project $SomeProjectStringObj -User $SomeUserStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -Body
An object of type Google.Apis.CloudUserAccounts.vm_beta.Data.PublicKey

```yaml
Type: PublicKey
Parameter Sets: WithBody
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -CreationTimestamp
\[Output Only\] Creation timestamp in RFC3339 text format.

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

### -Description
An optional textual description of the resource; provided by the client when the resource is created.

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

### -ExpirationTimestamp
Optional expiration timestamp.
If provided, the timestamp must be in RFC3339 text format.
If not provided, the public key never expires.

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

### -Fingerprint
\[Output Only\] The fingerprint of the key is defined by RFC4716 to be the MD5 digest of the public key.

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

### -Key
Public key text in SSH format, defined by RFC4253 section 6.6.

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

### -Project
Project ID for this request.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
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
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -User
Name of the user for this request.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 4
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

### Google.Apis.CloudUserAccounts.vm_beta.Data.PublicKey
An object of type Google.Apis.CloudUserAccounts.vm_beta.Data.PublicKey

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
Project ID for this request.

### System.String
The email account to be targeted by the service account.

### System.String
Name of the user for this request.  
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[Delete-GCloudUserAccountsVm_betaUsers]]  
[[Get-GCloudUserAccountsVm_betaUsers]]  
[[Insert-GCloudUserAccountsVm_betaUsers]]  
[[List-GCloudUserAccountsVm_betaUsers]]  
[[RemovePublicKey-GCloudUserAccountsVm_betaUsers]]

<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>



