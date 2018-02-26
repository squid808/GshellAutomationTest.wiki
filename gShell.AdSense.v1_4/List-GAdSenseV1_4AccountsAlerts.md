# <a name="topofpage"></a>List-GAdSenseV1_4AccountsAlerts
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
List the alerts for the specified AdSense account.  
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

```
List-GAdSenseV1_4AccountsAlerts [-AccountId] <String> [[-Locale] <String>]
 [-StandardQueryParams <AdSenseStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
List the alerts for the specified AdSense account.  
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> List-GAdSenseV1_4AccountsAlerts -AccountId $SomeAccountIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -AccountId
Account for which to retrieve the alerts.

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

### -Locale
The locale to use for translating alert messages.
The account locale will be used if this is not supplied.
The AdSense default (English) will be used if the supplied locale is invalid or unsupported.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -StandardQueryParams
The standard query parameters for this Api, created with New-GAdSenseStandardQueryParameters or by creating a new object of type gShell.AdSense.v1_4.AdSenseStandardQueryParameters

```yaml
Type: AdSenseStandardQueryParameters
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
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### System.String
Account for which to retrieve the alerts.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
The locale to use for translating alert messages.
The account locale will be used if this is not supplied.
The AdSense default (English) will be used if the supplied locale is invalid or unsupported.

### System.String
The email account to be targeted by the service account.  
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[Delete-GAdSenseV1_4AccountsAlerts]]

<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>



