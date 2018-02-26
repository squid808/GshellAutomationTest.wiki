# <a name="topofpage"></a>Generate-GAdSenseV1_4AccountsReportsSaved
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Generate an AdSense report based on the saved report ID sent in the query parameters.  
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

```
Generate-GAdSenseV1_4AccountsReportsSaved [-AccountId] <String> [-SavedReportId] <String> [[-Locale] <String>]
 [[-MaxResults] <Int32>] [[-StartIndex] <Int32>] [-StandardQueryParams <AdSenseStandardQueryParameters>]
 [[-TargetUserEmail] <String>] [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Generate an AdSense report based on the saved report ID sent in the query parameters.  
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> Generate-GAdSenseV1_4AccountsReportsSaved -AccountId $SomeAccountIdStringObj -SavedReportId $SomeSavedReportIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -AccountId
Account to which the saved reports belong.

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
Optional locale to use for translating report output to a local language.
Defaults to 'en_US' if not specified.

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

### -MaxResults
The maximum number of rows of report data to return.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -SavedReportId
The saved report to retrieve.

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

### -StartIndex
Index of the first row of report data to return.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -TargetUserEmail
The email account to be targeted by the service account.

```yaml
Type: String
Parameter Sets: (All)
Aliases: ServiceAccountTarget

Required: False
Position: 6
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
Account to which the saved reports belong.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
Optional locale to use for translating report output to a local language.
Defaults to 'en_US' if not specified.

### System.Int32
The maximum number of rows of report data to return.

### System.String
The saved report to retrieve.

### System.Int32
Index of the first row of report data to return.

### System.String
The email account to be targeted by the service account.  
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[List-GAdSenseV1_4AccountsReportsSaved]]

<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>



