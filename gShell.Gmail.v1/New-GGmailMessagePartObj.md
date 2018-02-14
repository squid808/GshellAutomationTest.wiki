# <a name="TopOfPage"></a>New-GGmailMessagePartObj

## SYNOPSIS
{{Fill in the Synopsis}}  
<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>

<br>
## SYNTAX

```
New-GGmailMessagePartObj [[-Body] <MessagePartBody>] [[-Filename] <String>]
 [[-Headers] <System.Collections.Generic.IList`1[Google.Apis.Gmail.v1.Data.MessagePartHeader]>]
 [[-MimeType] <String>] [[-PartId] <String>]
 [[-Parts] <System.Collections.Generic.IList`1[Google.Apis.Gmail.v1.Data.MessagePart]>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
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

### -Body
The message part body for this part, which may be empty for container MIME message parts.

```yaml
Type: MessagePartBody
Parameter Sets: (All)
Aliases:

Required: False
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Filename
The filename of the attachment.
Only present if this message part represents an attachment.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Headers
List of headers on this message part.
For the top-level message part, representing the entire message payload, it will contain the standard RFC 2822 email headers such as To, From, and Subject.

```yaml
Type: System.Collections.Generic.IList`1[Google.Apis.Gmail.v1.Data.MessagePartHeader]
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -MimeType
The MIME type of the message part.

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

### -PartId
The immutable ID of the message part.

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

### -Parts
The child MIME message parts of this part.
This only applies to container MIME message parts, for example multipart/*.
For non- container MIME message part types, such as text/plain, this field is empty.
For more information, see RFC 1521.

```yaml
Type: System.Collections.Generic.IList`1[Google.Apis.Gmail.v1.Data.MessagePart]
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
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

### Google.Apis.Gmail.v1.Data.MessagePartBody
System.String
System.Collections.Generic.IList`1[[Google.Apis.Gmail.v1.Data.MessagePartHeader, Google.Apis.Gmail.v1, Version=1.30.0.1034, Culture=neutral, PublicKeyToken=4b01fa6e34db77ab]]
System.Collections.Generic.IList`1[[Google.Apis.Gmail.v1.Data.MessagePart, Google.Apis.Gmail.v1, Version=1.30.0.1034, Culture=neutral, PublicKeyToken=4b01fa6e34db77ab]]
  
<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>

<br>
## OUTPUTS

### Google.Apis.Gmail.v1.Data.MessagePart
  
<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>

<br>
## NOTES  
<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>

<br>
## RELATED LINKS

<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>
