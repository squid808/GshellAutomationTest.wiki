# <a name="topofpage"></a>New-GGmailSmtpMsaObj
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
{{Fill in the Synopsis}}  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

```
New-GGmailSmtpMsaObj [[-Host] <String>] [[-Password] <String>] [[-Port] <Int32>] [[-SecurityMode] <String>]
 [[-Username] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
{{Fill in the Description}}  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### Example 1
```powershell
PS C:\> {{ Add example code here }}
```

{{ Add example description here }}  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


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
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### System.String
System.Nullable`1[[System.Int32, mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089]]
  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS

### Google.Apis.Gmail.v1.Data.SmtpMsa
  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[]]

<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>
