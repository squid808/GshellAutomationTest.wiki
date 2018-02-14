# <a name="TopOfPage"></a>New-GGmailSendAsObj

## SYNOPSIS
{{Fill in the Synopsis}}  
<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>

<br>
## SYNTAX

```
New-GGmailSendAsObj [[-DisplayName] <String>] [[-IsDefault] <Boolean>] [[-IsPrimary] <Boolean>]
 [[-ReplyToAddress] <String>] [[-SendAsEmail] <String>] [[-Signature] <String>] [[-SmtpMsa] <SmtpMsa>]
 [[-TreatAsAlias] <Boolean>] [[-VerificationStatus] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>

<br>
## DESCRIPTION
{{Fill in the Description}}  
<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>

<br>
## EXAMPLES

### Example 1
```powershell
PS C:\> {{ Add example code here }}
```

{{ Add example description here }}  
<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>

<br>
## PARAMETERS

### -DisplayName
A name that appears in the 'From:' header for mail sent using this alias.
For custom 'from' addresses, when this is empty, Gmail will populate the 'From:' header with the name that is used for the primary address associated with the account.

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

### -IsDefault
Whether this address is selected as the default 'From:' address in situations such as composing a new message or sending a vacation auto-reply.
Every Gmail account has exactly one default send-as address, so the only legal value that clients may write to this field is true.
Changing this from false to true for an address will result in this field becoming false for the other previous default address.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -IsPrimary
Whether this address is the primary address used to login to the account.
Every Gmail account has exactly one primary address, and it cannot be deleted from the collection of send-as aliases.
This field is read-only.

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

### -ReplyToAddress
An optional email address that is included in a 'Reply-To:' header for mail sent using this alias.
If this is empty, Gmail will not generate a 'Reply-To:' header.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -SendAsEmail
The email address that appears in the 'From:' header for mail sent using this alias.
This is read-only for all operations except create.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Signature
An optional HTML signature that is included in messages composed with this alias in the Gmail web UI.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -SmtpMsa
An optional SMTP service that will be used as an outbound relay for mail sent using this alias.
If this is empty, outbound mail will be sent directly from Gmail's servers to the destination SMTP service.
This setting only applies to custom 'from' aliases.

```yaml
Type: SmtpMsa
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -TreatAsAlias
Whether Gmail should  treat this address as an alias for the user's primary email address.
This setting only applies to custom 'from' aliases.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -VerificationStatus
Indicates whether this address has been verified for use as a send-as alias.
Read-only.
This setting only applies to custom 'from' aliases.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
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
<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>

<br>
## INPUTS

### System.String
System.Nullable`1[[System.Boolean, mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089]]
Google.Apis.Gmail.v1.Data.SmtpMsa
  
<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>

<br>
## OUTPUTS

### Google.Apis.Gmail.v1.Data.SendAs
  
<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>

<br>
## NOTES  
<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>

<br>
## RELATED LINKS

<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>
