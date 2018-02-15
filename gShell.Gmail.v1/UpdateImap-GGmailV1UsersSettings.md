# <a name="topofpage"></a>UpdateImap-GGmailV1UsersSettings
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Updates IMAP settings.  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

### WithBody (Default)
```
UpdateImap-GGmailV1UsersSettings [-UserId] <String> [-Body] <ImapSettings>
 [-StandardQueryParams <GmailStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
UpdateImap-GGmailV1UsersSettings [-UserId] <String> [-AutoExpunge <Boolean>] [-Enabled <Boolean>]
 [-ExpungeBehavior <String>] [-MaxFolderSize <Int32>] [-StandardQueryParams <GmailStandardQueryParameters>]
 [[-TargetUserEmail] <String>] [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Updates IMAP settings.  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> UpdateImap-GGmailV1UsersSettings -UserId $SomeUserIdStringObj -Body (New-GGmailImapSettingsObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> UpdateImap-GGmailV1UsersSettings -UserId $SomeUserIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -AutoExpunge
If this value is true, Gmail will immediately expunge a message when it is marked as deleted in IMAP.
Otherwise, Gmail will wait for an update from the client before expunging messages marked as deleted.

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

### -Body
An object of type Google.Apis.Gmail.v1.Data.ImapSettings

```yaml
Type: ImapSettings
Parameter Sets: WithBody
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Enabled
Whether IMAP is enabled for the account.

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

### -ExpungeBehavior
The action that will be executed on a message when it is marked as deleted and expunged from the last visible IMAP folder.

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

### -MaxFolderSize
An optional limit on the number of messages that an IMAP folder may contain.
Legal values are 0, 1000, 2000, 5000 or 10000.
A value of zero is interpreted to mean that there is no limit.

```yaml
Type: Int32
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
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

### Google.Apis.Gmail.v1.Data.ImapSettings
An object of type Google.Apis.Gmail.v1.Data.ImapSettings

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
[[UpdateAutoForwarding-GGmailV1UsersSettings]]  
[[UpdatePop-GGmailV1UsersSettings]]  
[[UpdateVacation-GGmailV1UsersSettings]]

<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>



