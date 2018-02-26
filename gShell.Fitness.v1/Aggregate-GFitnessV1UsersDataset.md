# Aggregate-GFitnessV1UsersDataset

## SYNOPSIS
Aggregates data of a certain type or stream into buckets divided by a given type of boundary.

## SYNTAX

### WithBody (Default)
```
Aggregate-GFitnessV1UsersDataset [-UserId] <String> [-Body] <AggregateRequest>
 [-StandardQueryParams <FitnessStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
Aggregate-GFitnessV1UsersDataset [-UserId] <String>
 [-AggregateBy <System.Collections.Generic.IList`1[Google.Apis.Fitness.v1.Data.AggregateBy]>]
 [-BucketByActivitySegment <BucketByActivity>] [-BucketByActivityType <BucketByActivity>]
 [-BucketBySession <BucketBySession>] [-BucketByTime <BucketByTime>] [-EndTimeMillis <Int64>]
 [-FilteredDataQualityStandard <System.Collections.Generic.IList`1[System.String]>] [-StartTimeMillis <Int64>]
 [-StandardQueryParams <FitnessStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Aggregates data of a certain type or stream into buckets divided by a given type of boundary.
Multiple data sets of multiple types and from multiple sources can be aggreated into exactly one bucket type per request.

## EXAMPLES

### EXAMPLE 1
```
PS C:\> Aggregate-GFitnessV1UsersDataset -UserId $SomeUserIdStringObj -Body (New-GFitnessAggregateRequestObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> Aggregate-GFitnessV1UsersDataset -UserId $SomeUserIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

## PARAMETERS

### -AggregateBy
The specification of data to be aggregated.
At least one aggregateBy spec must be provided.
All data that is specified will be aggregated using the same bucketing criteria.
There will be one dataset in the response for every aggregateBy spec.

```yaml
Type: System.Collections.Generic.IList`1[Google.Apis.Fitness.v1.Data.AggregateBy]
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Body
An object of type Google.Apis.Fitness.v1.Data.AggregateRequest

```yaml
Type: AggregateRequest
Parameter Sets: WithBody
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -BucketByActivitySegment
Specifies that data be aggregated each activity segment recored for a user.
Similar to bucketByActivitySegment, but bucketing is done for each activity segment rather than all segments of the same type.
Mutually exclusive of other bucketing specifications.

```yaml
Type: BucketByActivity
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -BucketByActivityType
Specifies that data be aggregated by the type of activity being performed when the data was recorded.
All data that was recorded during a certain activity type (for the given time range) will be aggregated into the same bucket.
Data that was recorded while the user was not active will not be included in the response.
Mutually exclusive of other bucketing specifications.

```yaml
Type: BucketByActivity
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -BucketBySession
Specifies that data be aggregated by user sessions.
Data that does not fall within the time range of a session will not be included in the response.
Mutually exclusive of other bucketing specifications.

```yaml
Type: BucketBySession
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -BucketByTime
Specifies that data be aggregated by a single time interval.
Mutually exclusive of other bucketing specifications.

```yaml
Type: BucketByTime
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -EndTimeMillis
The end of a window of time.
Data that intersects with this time window will be aggregated.
The time is in milliseconds since epoch, inclusive.

```yaml
Type: Int64
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -FilteredDataQualityStandard
A list of acceptable data quality standards.
Only data points which conform to at least one of the specified data quality standards will be returned.
If the list is empty, all data points are returned.

```yaml
Type: System.Collections.Generic.IList`1[System.String]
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

### -StandardQueryParams
The standard query parameters for this Api, created with New-GFitnessStandardQueryParameters or by creating a new object of type gShell.Fitness.v1.FitnessStandardQueryParameters

```yaml
Type: FitnessStandardQueryParameters
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -StartTimeMillis
The start of a window of time.
Data that intersects with this time window will be aggregated.
The time is in milliseconds since epoch, inclusive.

```yaml
Type: Int64
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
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
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -UserId
Aggregate data for the person identified.
Use me to indicate the authenticated user.
Only me is supported at this time.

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

## INPUTS

### Google.Apis.Fitness.v1.Data.AggregateRequest
An object of type Google.Apis.Fitness.v1.Data.AggregateRequest

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
The email account to be targeted by the service account.

### System.String
Aggregate data for the person identified.
Use me to indicate the authenticated user.
Only me is supported at this time.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

