# <a name="topofpage"></a>Generate-GAdSenseV1_4Reports
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Generate an AdSense report based on the report request sent in the query parameters.  
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

### Default (Default)
```
Generate-GAdSenseV1_4Reports [-StartDate] <String> [-EndDate] <String>
 [[-AccountId] <Google.Apis.Util.Repeatable`1[System.String]>] [[-Currency] <String>]
 [[-Dimension] <Google.Apis.Util.Repeatable`1[System.String]>]
 [[-Filter] <Google.Apis.Util.Repeatable`1[System.String]>] [[-Locale] <String>] [[-MaxResults] <Int32>]
 [[-Metric] <Google.Apis.Util.Repeatable`1[System.String]>]
 [[-Sort] <Google.Apis.Util.Repeatable`1[System.String]>] [[-StartIndex] <Int32>]
 [[-UseTimezoneReporting] <Boolean>] [-StandardQueryParams <AdSenseStandardQueryParameters>]
 [[-TargetUserEmail] <String>] [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### Media
```
Generate-GAdSenseV1_4Reports [-StartDate] <String> [-EndDate] <String>
 [[-AccountId] <Google.Apis.Util.Repeatable`1[System.String]>] [[-Currency] <String>]
 [[-Dimension] <Google.Apis.Util.Repeatable`1[System.String]>]
 [[-Filter] <Google.Apis.Util.Repeatable`1[System.String]>] [[-Locale] <String>] [[-MaxResults] <Int32>]
 [[-Metric] <Google.Apis.Util.Repeatable`1[System.String]>]
 [[-Sort] <Google.Apis.Util.Repeatable`1[System.String]>] [[-StartIndex] <Int32>]
 [[-UseTimezoneReporting] <Boolean>] [-DownloadPath] <String>
 [-StandardQueryParams <AdSenseStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Generate an AdSense report based on the report request sent in the query parameters.
Returns the result as JSON; to retrieve output in CSV format specify 'alt=csv' as a query parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> Generate-GAdSenseV1_4Reports -StartDate $SomeStartDateStringObj -EndDate $SomeEndDateStringObj -DownloadPath $SomeDownloadPathStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> Generate-GAdSenseV1_4Reports -StartDate $SomeStartDateStringObj -EndDate $SomeEndDateStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -AccountId
Accounts upon which to report.

```yaml
Type: Google.Apis.Util.Repeatable`1[System.String]
Parameter Sets: (All)
Aliases:

Required: False
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Currency
Optional currency to use when reporting on monetary metrics.
Defaults to the account's currency if not set.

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

### -Dimension
Dimensions to base the report on.

```yaml
Type: Google.Apis.Util.Repeatable`1[System.String]
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -DownloadPath
The target download path of the file, including filename and extension.

```yaml
Type: String
Parameter Sets: Media
Aliases:

Required: True
Position: 3
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -EndDate
End of the date range to report on in 'YYYY-MM-DD' format, inclusive.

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

### -Filter
Filters to be run on the report.

```yaml
Type: Google.Apis.Util.Repeatable`1[System.String]
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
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
Position: 6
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
Position: 7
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
Position: 8
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Metric
Numeric columns to include in the report.

```yaml
Type: Google.Apis.Util.Repeatable`1[System.String]
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Sort
The name of a dimension or metric to sort the resulting report on, optionally prefixed with '+' to sort ascending or '-' to sort descending.
If no prefix is specified, the column is sorted ascending.

```yaml
Type: Google.Apis.Util.Repeatable`1[System.String]
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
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

### -StartDate
Start of the date range to report on in 'YYYY-MM-DD' format, inclusive.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 11
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -StartIndex
Index of the first row of report data to return.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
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
Position: 13
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -UseTimezoneReporting
Whether the report should be generated in the AdSense account's local timezone.
If false default PST/PDT timezone will be used.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 14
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
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### System.String[]
Accounts upon which to report.

### System.String
Optional currency to use when reporting on monetary metrics.
Defaults to the account's currency if not set.

### System.String[]
Dimensions to base the report on.

### System.String
The target download path of the file, including filename and extension.

### System.String
End of the date range to report on in 'YYYY-MM-DD' format, inclusive.

### System.String[]
Filters to be run on the report.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
Optional locale to use for translating report output to a local language.
Defaults to 'en_US' if not specified.

### System.Int32
The maximum number of rows of report data to return.

### System.String[]
Numeric columns to include in the report.

### System.String[]
The name of a dimension or metric to sort the resulting report on, optionally prefixed with '+' to sort ascending or '-' to sort descending.
If no prefix is specified, the column is sorted ascending.

### System.String
Start of the date range to report on in 'YYYY-MM-DD' format, inclusive.

### System.Int32
Index of the first row of report data to return.

### System.String
The email account to be targeted by the service account.

### System.Boolean
Whether the report should be generated in the AdSense account's local timezone.
If false default PST/PDT timezone will be used.  
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[]]

<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>



