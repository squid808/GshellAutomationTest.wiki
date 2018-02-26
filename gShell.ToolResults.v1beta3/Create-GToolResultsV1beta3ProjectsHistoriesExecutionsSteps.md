# Create-GToolResultsV1beta3ProjectsHistoriesExecutionsSteps

## SYNOPSIS
Creates a Step.

## SYNTAX

### WithBody (Default)
```
Create-GToolResultsV1beta3ProjectsHistoriesExecutionsSteps [-ProjectId] <String> [-HistoryId] <String>
 [-ExecutionId] <String> [[-RequestId] <String>] [-Body] <Step>
 [-StandardQueryParams <ToolResultsStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
Create-GToolResultsV1beta3ProjectsHistoriesExecutionsSteps [-ProjectId] <String> [-HistoryId] <String>
 [-ExecutionId] <String> [[-RequestId] <String>] [-CompletionTime <Timestamp>] [-CreationTime <Timestamp>]
 [-Description <String>] [-DeviceUsageDuration <Duration>]
 [-DimensionValue <System.Collections.Generic.IList`1[Google.Apis.ToolResults.v1beta3.Data.StepDimensionValueEntry]>]
 [-HasImages <Boolean>]
 [-Labels <System.Collections.Generic.IList`1[Google.Apis.ToolResults.v1beta3.Data.StepLabelsEntry]>]
 [-Name <String>] [-Outcome <Outcome>] [-RunDuration <Duration>] [-State <String>] [-StepId <String>]
 [-TestExecutionStep <TestExecutionStep>] [-ToolExecutionStep <ToolExecutionStep>]
 [-StandardQueryParams <ToolResultsStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Creates a Step.

The returned Step will have the id set.

May return any of the following canonical error codes:

- PERMISSION_DENIED - if the user is not authorized to write to project - INVALID_ARGUMENT - if the request is malformed - FAILED_PRECONDITION - if the step is too large (more than 10Mib) - NOT_FOUND - if the containing Execution does not exist

## EXAMPLES

### EXAMPLE 1
```
PS C:\> Create-GToolResultsV1beta3ProjectsHistoriesExecutionsSteps -ProjectId $SomeProjectIdStringObj -HistoryId $SomeHistoryIdStringObj -ExecutionId $SomeExecutionIdStringObj -Body (New-GToolResultsStepObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> Create-GToolResultsV1beta3ProjectsHistoriesExecutionsSteps -ProjectId $SomeProjectIdStringObj -HistoryId $SomeHistoryIdStringObj -ExecutionId $SomeExecutionIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

## PARAMETERS

### -Body
An object of type Google.Apis.ToolResults.v1beta3.Data.Step

```yaml
Type: Step
Parameter Sets: WithBody
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -CompletionTime
The time when the step status was set to complete.

This value will be set automatically when state transitions to COMPLETE.

- In response: set if the execution state is COMPLETE. - In create/update request: never set

```yaml
Type: Timestamp
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -CreationTime
The time when the step was created.

- In response: always set - In create/update request: never set

```yaml
Type: Timestamp
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Description
A description of this tool For example: mvn clean package -D skipTests=true

- In response: present if set by create/update request - In create/update request: optional

```yaml
Type: String
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -DeviceUsageDuration
How much the device resource is used to perform the test.

This is the device usage used for billing purpose, which is different from the run_duration, for example, infrastructure failure won't be charged for device usage.

PRECONDITION_FAILED will be returned if one attempts to set a device_usage on a step which already has this field set.

- In response: present if previously set. - In create request: optional - In update request: optional

```yaml
Type: Duration
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -DimensionValue
If the execution containing this step has any dimension_definition set, then this field allows the child to specify the values of the dimensions.

The keys must exactly match the dimension_definition of the execution.

For example, if the execution has \`dimension_definition = \['attempt', 'device'\]\` then a step must define values for those dimensions, eg.
\`dimension_value = \['attempt': '1', 'device': 'Nexus 6'\]\`

If a step does not participate in one dimension of the matrix, the value for that dimension should be empty string.
For example, if one of the tests is executed by a runner which does not support retries, the step could have \`dimension_value = \['attempt': '', 'device': 'Nexus 6'\]\`

If the step does not participate in any dimensions of the matrix, it may leave dimension_value unset.

A PRECONDITION_FAILED will be returned if any of the keys do not exist in the dimension_definition of the execution.

A PRECONDITION_FAILED will be returned if another step in this execution already has the same name and dimension_value, but differs on other data fields, for example, step field is different.

A PRECONDITION_FAILED will be returned if dimension_value is set, and there is a dimension_definition in the execution which is not specified as one of the keys.

- In response: present if set by create - In create request: optional - In update request: never set

```yaml
Type: System.Collections.Generic.IList`1[Google.Apis.ToolResults.v1beta3.Data.StepDimensionValueEntry]
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ExecutionId
A Execution id.

Required.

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

### -HasImages
Whether any of the outputs of this step are images whose thumbnails can be fetched with ListThumbnails.

- In response: always set - In create/update request: never set

```yaml
Type: Boolean
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -HistoryId
A History id.

Required.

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

### -Labels
Arbitrary user-supplied key/value pairs that are associated with the step.

Users are responsible for managing the key namespace such that keys don't accidentally collide.

An INVALID_ARGUMENT will be returned if the number of labels exceeds 100 or if the length of any of the keys or values exceeds 100 characters.

- In response: always set - In create request: optional - In update request: optional; any new key/value pair will be added to the map, and any new value for an existing key will update that key's value

```yaml
Type: System.Collections.Generic.IList`1[Google.Apis.ToolResults.v1beta3.Data.StepLabelsEntry]
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Name
A short human-readable name to display in the UI.
Maximum of 100 characters.
For example: Clean build

A PRECONDITION_FAILED will be returned upon creating a new step if it shares its name and dimension_value with an existing step.
If two steps represent a similar action, but have different dimension values, they should share the same name.
For instance, if the same set of tests is run on two different platforms, the two steps should have the same name.

- In response: always set - In create request: always set - In update request: never set

```yaml
Type: String
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Outcome
Classification of the result, for example into SUCCESS or FAILURE

- In response: present if set by create/update request - In create/update request: optional

```yaml
Type: Outcome
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ProjectId
A Project id.

Required.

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

### -RequestId
A unique request ID for server to detect duplicated requests.
For example, a UUID.

Optional, but strongly recommended.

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

### -RunDuration
How long it took for this step to run.

If unset, this is set to the difference between creation_time and completion_time when the step is set to the COMPLETE state.
In some cases, it is appropriate to set this value separately: For instance, if a step is created, but the operation it represents is queued for a few minutes before it executes, it would be appropriate not to include the time spent queued in its run_duration.

PRECONDITION_FAILED will be returned if one attempts to set a run_duration on a step which already has this field set.

- In response: present if previously set; always present on COMPLETE step - In create request: optional - In update request: optional

```yaml
Type: Duration
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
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

### -State
The initial state is IN_PROGRESS.
The only legal state transitions are * IN_PROGRESS -\> COMPLETE

A PRECONDITION_FAILED will be returned if an invalid transition is requested.

It is valid to create Step with a state set to COMPLETE.
The state can only be set to COMPLETE once.
A PRECONDITION_FAILED will be returned if the state is set to COMPLETE multiple times.

- In response: always set - In create/update request: optional

```yaml
Type: String
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -StepId
A unique identifier within a Execution for this Step.

Returns INVALID_ARGUMENT if this field is set or overwritten by the caller.

- In response: always set - In create/update request: never set

```yaml
Type: String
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
Position: 6
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -TestExecutionStep
An execution of a test runner.

```yaml
Type: TestExecutionStep
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ToolExecutionStep
An execution of a tool (used for steps we don't explicitly support).

```yaml
Type: ToolExecutionStep
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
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

### Google.Apis.ToolResults.v1beta3.Data.Step
An object of type Google.Apis.ToolResults.v1beta3.Data.Step

### System.String
A Execution id.

Required.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
A History id.

Required.

### System.String
A Project id.

Required.

### System.String
A unique request ID for server to detect duplicated requests.
For example, a UUID.

Optional, but strongly recommended.

### System.String
The email account to be targeted by the service account.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

