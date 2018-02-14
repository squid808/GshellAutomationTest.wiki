# <a name="TopOfPage"></a>New-GGmailSmtpMsaObj

## SYNOPSIS
{{Fill in the Synopsis}}  
<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>

<br>
## SYNTAX

```
New-GGmailSmtpMsaObj [[-Host] <String>] [[-Password] <String>] [[-Port] <Int32>] [[-SecurityMode] <String>]
 [[-Username] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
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

### -Host
The hostname of the SMTP service.
Required.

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

### -Password
The password that will be used for authentication with the SMTP service.
This is a write-only field that can be specified in requests to create or update SendAs settings; it is never populated in responses.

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

### -Port
The port of the SMTP service.
Required.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -SecurityMode
The protocol that will be used to secure communication with the SMTP service.
Required.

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

### -Username
The username that will be used for authentication with the SMTP service.
This is a write-only field that can be specified in requests to create or update SendAs settings; it is never populated in responses.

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
System.Nullable`1[[System.Int32, mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089]]
  
<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>

<br>
## OUTPUTS

### Google.Apis.Gmail.v1.Data.SmtpMsa
  
<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>

<br>
## NOTES  
<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>

<br>
## RELATED LINKS

<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>
