# BatchCreate-GToolResultsV1beta3ProjectsHistoriesExecutionsStepsPerfSampleSeriesSamples

## SYNOPSIS
Creates a batch of PerfSamples - a client can submit multiple batches of Perf Samples through repeated calls to this method in order to split up a large request payload - duplicates and existing timestamp entries will be ignored.

## SYNTAX

### WithBody (Default)
```
BatchCreate-GToolResultsV1beta3ProjectsHistoriesExecutionsStepsPerfSampleSeriesSamples [-ProjectId] <String>
 [-HistoryId] <String> [-ExecutionId] <String> [-StepId] <String> [-SampleSeriesId] <String>
 [-Body] <BatchCreatePerfSamplesRequest> [-StandardQueryParams <ToolResultsStandardQueryParameters>]
 [[-TargetUserEmail] <String>] [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
BatchCreate-GToolResultsV1beta3ProjectsHistoriesExecutionsStepsPerfSampleSeriesSamples [-ProjectId] <String>
 [-HistoryId] <String> [-ExecutionId] <String> [-StepId] <String> [-SampleSeriesId] <String>
 [-PerfSamples <System.Collections.Generic.IList`1[Google.Apis.ToolResults.v1beta3.Data.PerfSample]>]
 [-StandardQueryParams <ToolResultsStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Creates a batch of PerfSamples - a client can submit multiple batches of Perf Samples through repeated calls to this method in order to split up a large request payload - duplicates and existing timestamp entries will be ignored.
- the batch operation may partially succeed - the set of elements successfully inserted is returned in the response (omits items which already existed in the database).

May return any of the following canonical error codes: - NOT_FOUND - The containing PerfSampleSeries does not exist

## EXAMPLES

### EXAMPLE 1
```
PS C:\> BatchCreate-GToolResultsV1beta3ProjectsHistoriesExecutionsStepsPerfSampleSeriesSamples -ProjectId $SomeProjectIdStringObj -HistoryId $SomeHistoryIdStringObj -ExecutionId $SomeExecutionIdStringObj -StepId $SomeStepIdStringObj -SampleSeriesId $SomeSampleSeriesIdStringObj -Body (New-GToolResultsBatchCreatePerfSamplesRequestObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> BatchCreate-GToolResultsV1beta3ProjectsHistoriesExecutionsStepsPerfSampleSeriesSamples -ProjectId $SomeProjectIdStringObj -HistoryId $SomeHistoryIdStringObj -ExecutionId $SomeExecutionIdStringObj -StepId $SomeStepIdStringObj -SampleSeriesId $SomeSampleSeriesIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

## PARAMETERS

### -Body
An object of type Google.Apis.ToolResults.v1beta3.Data.BatchCreatePerfSamplesRequest

```yaml
Type: BatchCreatePerfSamplesRequest
Parameter Sets: WithBody
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ExecutionId
A tool results execution ID.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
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
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -HistoryId
A tool results history ID.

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

### -PerfSamples
The set of PerfSamples to create should not include existing timestamps

```yaml
Type: System.Collections.Generic.IList`1[Google.Apis.ToolResults.v1beta3.Data.PerfSample]
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ProjectId
The cloud project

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

### -SampleSeriesId
A sample series id

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 5
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -StandardQueryParams
The standard query parameters for this Api, created with New-GToolResultsStandardQueryParameters or by creating a new object of type gShell.ToolResults.v1beta3.ToolResultsStandardQueryParameters

```yaml
Type: ToolResultsStandardQueryParameters
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -StepId
A tool results step ID.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 6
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
Position: 7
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

## INPUTS

### Google.Apis.ToolResults.v1beta3.Data.BatchCreatePerfSamplesRequest
An object of type Google.Apis.ToolResults.v1beta3.Data.BatchCreatePerfSamplesRequest

### System.String
A tool results execution ID.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
A tool results history ID.

### System.String
The cloud project

### System.String
A sample series id

### System.String
A tool results step ID.

### System.String
The email account to be targeted by the service account.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

