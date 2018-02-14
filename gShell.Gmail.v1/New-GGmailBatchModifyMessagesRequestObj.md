# <a name="TopOfPage"></a>New-GGmailBatchModifyMessagesRequestObj

## SYNOPSIS
{{Fill in the Synopsis}}  
<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>

<br>
## SYNTAX

```
New-GGmailBatchModifyMessagesRequestObj [[-AddLabelIds] <System.Collections.Generic.IList`1[System.String]>]
 [[-Ids] <System.Collections.Generic.IList`1[System.String]>]
 [[-RemoveLabelIds] <System.Collections.Generic.IList`1[System.String]>] [-WhatIf] [-Confirm]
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

### -AddLabelIds
A list of label IDs to add to messages.

```yaml
Type: System.Collections.Generic.IList`1[System.String]
Parameter Sets: (All)
Aliases:

Required: False
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Ids
The IDs of the messages to modify.
There is a limit of 1000 ids per request.

```yaml
Type: System.Collections.Generic.IList`1[System.String]
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -RemoveLabelIds
A list of label IDs to remove from messages.

```yaml
Type: System.Collections.Generic.IList`1[System.String]
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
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

### System.Collections.Generic.IList`1[[System.String, mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089]]
  
<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>

<br>
## OUTPUTS

### Google.Apis.Gmail.v1.Data.BatchModifyMessagesRequest
  
<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>

<br>
## NOTES  
<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>

<br>
## RELATED LINKS

<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>
