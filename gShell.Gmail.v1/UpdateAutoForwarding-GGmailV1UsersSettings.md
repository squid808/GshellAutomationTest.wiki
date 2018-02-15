# <a name="topofpage"></a>UpdateAutoForwarding-GGmailV1UsersSettings
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Updates the auto-forwarding setting for the specified account.  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

### WithBody (Default)
```
UpdateAutoForwarding-GGmailV1UsersSettings [-UserId] <String> [-Body] <AutoForwarding>
 [-StandardQueryParams <GmailStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
UpdateAutoForwarding-GGmailV1UsersSettings [-UserId] <String> [-Disposition <String>] [-EmailAddress <String>]
 [-Enabled <Boolean>] [-StandardQueryParams <GmailStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Updates the auto-forwarding setting for the specified account.
A verified forwarding address must be specified when auto-forwarding is enabled.

This method is only available to service account clients that have been delegated domain-wide authority.  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> UpdateAutoForwarding-GGmailV1UsersSettings -UserId $SomeUserIdStringObj -Body (New-GGmailAutoForwardingObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> UpdateAutoForwarding-GGmailV1UsersSettings -UserId $SomeUserIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -Body
An object of type Google.Apis.Gmail.v1.Data.AutoForwarding

```yaml
Type: AutoForwarding
Parameter Sets: WithBody
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Disposition
The state that a message should be left in after it has been forwarded.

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

### -EmailAddress
Email address to which all incoming messages are forwarded.
This email address must be a verified member of the forwarding addresses.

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

### -Enabled
Whether all incoming mail is automatically forwarded to another address.

```yaml
Type: Boolean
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

### -StandardQueryParams
The standard query parameters for this Api, created with New-GGmailStandardQueryParameters or by creating a new object of type gShell.Gmail.v1.GmailStandardQueryParameters

```yaml
Type: GmailStandardQueryParameters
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

### -UserId
User's email address.
The special value 'me' can be used to indicate the authenticated user.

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
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### Google.Apis.Gmail.v1.Data.AutoForwarding
An object of type Google.Apis.Gmail.v1.Data.AutoForwarding

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
The email account to be targeted by the service account.

### System.String
User's email address.
The special value 'me' can be used to indicate the authenticated user.  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[GetAutoForwarding-GGmailV1UsersSettings]]  
[[GetImap-GGmailV1UsersSettings]]  
[[GetPop-GGmailV1UsersSettings]]  
[[GetVacation-GGmailV1UsersSettings]]  
[[UpdateImap-GGmailV1UsersSettings]]  
[[UpdatePop-GGmailV1UsersSettings]]  
[[UpdateVacation-GGmailV1UsersSettings]]

<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>



