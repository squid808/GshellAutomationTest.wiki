# <a name="topofpage"></a>Insert-GReplicapoolupdaterV1beta1RollingUpdates
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Inserts and starts a new update.  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapoolupdater.v1beta1 Index|gShell.Replicapoolupdater.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

### WithBody (Default)
```
Insert-GReplicapoolupdaterV1beta1RollingUpdates [-Project] <String> [-Zone] <String> [-Body] <RollingUpdate>
 [-StandardQueryParams <ReplicapoolupdaterStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
Insert-GReplicapoolupdaterV1beta1RollingUpdates [-Project] <String> [-Zone] <String> [-ActionType <String>]
 [-CreationTimestamp <String>] [-Description <String>] [-Error <ErrorData>] [-Id <String>]
 [-InstanceGroup <String>] [-InstanceGroupManager <String>] [-InstanceTemplate <String>] [-Kind <String>]
 [-OldInstanceTemplate <String>] [-Policy <PolicyData>] [-Progress <Int32>] [-SelfLink <String>]
 [-Status <String>] [-StatusMessage <String>] [-User <String>]
 [-StandardQueryParams <ReplicapoolupdaterStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapoolupdater.v1beta1 Index|gShell.Replicapoolupdater.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Inserts and starts a new update.  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapoolupdater.v1beta1 Index|gShell.Replicapoolupdater.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> Insert-GReplicapoolupdaterV1beta1RollingUpdates -Project $SomeProjectStringObj -Zone $SomeZoneStringObj -Body (New-GReplicapoolupdaterRollingUpdateObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> Insert-GReplicapoolupdaterV1beta1RollingUpdates -Project $SomeProjectStringObj -Zone $SomeZoneStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapoolupdater.v1beta1 Index|gShell.Replicapoolupdater.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -ActionType
Specifies the action to take for each instance within the instance group.
This can be RECREATE which will recreate each instance and is only available for managed instance groups.
It can also be REBOOT which performs a soft reboot for each instance and is only available for regular (non-managed) instance groups.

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

### -Body
An object of type Google.Apis.Replicapoolupdater.v1beta1.Data.RollingUpdate

```yaml
Type: RollingUpdate
Parameter Sets: WithBody
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -CreationTimestamp
\[Output Only\] Creation timestamp in RFC3339 text format.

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

### -Description
An optional textual description of the resource; provided by the client when the resource is created.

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

### -Error
\[Output Only\] Errors that occurred during the rolling update.

```yaml
Type: ErrorData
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

### -Id
\[Output Only\] Unique identifier for the resource; defined by the server.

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

### -InstanceGroup
Fully-qualified URL of an instance group being updated.
Exactly one of instanceGroupManager and instanceGroup must be set.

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

### -InstanceGroupManager
Fully-qualified URL of an instance group manager being updated.
Exactly one of instanceGroupManager and instanceGroup must be set.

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

### -InstanceTemplate
Fully-qualified URL of an instance template to apply.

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

### -Kind
\[Output Only\] Type of the resource.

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

### -OldInstanceTemplate
Fully-qualified URL of the instance template encountered while starting the update.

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

### -Policy
Parameters of the update process.

```yaml
Type: PolicyData
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Progress
\[Output Only\] An optional progress indicator that ranges from 0 to 100.
There is no requirement that this be linear or support any granularity of operations.
This should not be used to guess at when the update will be complete.
This number should be monotonically increasing as the update progresses.

```yaml
Type: Int32
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Project
The Google Developers Console project name.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -SelfLink
\[Output Only\] The fully qualified URL for the resource.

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

### -StandardQueryParams
The standard query parameters for this Api, created with New-GReplicapoolupdaterStandardQueryParameters or by creating a new object of type gShell.Replicapoolupdater.v1beta1.ReplicapoolupdaterStandardQueryParameters

```yaml
Type: ReplicapoolupdaterStandardQueryParameters
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Status
\[Output Only\] Status of the update.
Possible values are:

- 'ROLLING_FORWARD': The update is going forward.
- 'ROLLING_BACK': The update is being rolled back.
- 'PAUSED': The update is temporarily paused (inactive).
- 'ROLLED_OUT': The update is finished, all instances have been updated successfully.
- 'ROLLED_BACK': The update is finished, all instances have been reverted to the previous template.
- 'CANCELLED': The update is paused and no longer can be resumed, undefined how many instances are running in which template.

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

### -StatusMessage
\[Output Only\] An optional textual description of the current status of the update.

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
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -User
\[Output Only\] User who requested the update, for example: user@example.com.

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

### -Zone
The name of the zone in which the update's target resides.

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
<sub>[Back To Top](#topofpage) | [[gShell.Replicapoolupdater.v1beta1 Index|gShell.Replicapoolupdater.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### Google.Apis.Replicapoolupdater.v1beta1.Data.RollingUpdate
An object of type Google.Apis.Replicapoolupdater.v1beta1.Data.RollingUpdate

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
The Google Developers Console project name.

### System.String
The email account to be targeted by the service account.

### System.String
The name of the zone in which the update's target resides.  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapoolupdater.v1beta1 Index|gShell.Replicapoolupdater.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapoolupdater.v1beta1 Index|gShell.Replicapoolupdater.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapoolupdater.v1beta1 Index|gShell.Replicapoolupdater.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[Cancel-GReplicapoolupdaterV1beta1RollingUpdates]]  
[[Get-GReplicapoolupdaterV1beta1RollingUpdates]]  
[[List-GReplicapoolupdaterV1beta1RollingUpdates]]  
[[ListInstanceUpdates-GReplicapoolupdaterV1beta1RollingUpdates]]  
[[Pause-GReplicapoolupdaterV1beta1RollingUpdates]]  
[[Resume-GReplicapoolupdaterV1beta1RollingUpdates]]  
[[Rollback-GReplicapoolupdaterV1beta1RollingUpdates]]

<sub>[Back To Top](#topofpage) | [[gShell.Replicapoolupdater.v1beta1 Index|gShell.Replicapoolupdater.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>



