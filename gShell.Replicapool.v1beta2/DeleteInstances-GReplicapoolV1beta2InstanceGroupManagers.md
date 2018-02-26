# <a name="topofpage"></a>DeleteInstances-GReplicapoolV1beta2InstanceGroupManagers
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Deletes the specified instances.  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapool.v1beta2 Index|gShell.Replicapool.v1beta2]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

### WithBody (Default)
```
DeleteInstances-GReplicapoolV1beta2InstanceGroupManagers [-Project] <String> [-Zone] <String>
 [-InstanceGroupManager] <String> [-Body] <InstanceGroupManagersDeleteInstancesRequest>
 [-StandardQueryParams <ReplicapoolStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
DeleteInstances-GReplicapoolV1beta2InstanceGroupManagers [-Project] <String> [-Zone] <String>
 [-InstanceGroupManager] <String> [-Instances <System.Collections.Generic.IList`1[System.String]>]
 [-StandardQueryParams <ReplicapoolStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapool.v1beta2 Index|gShell.Replicapool.v1beta2]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Deletes the specified instances.
The instances are deleted, then removed from the instance group and any target pools of which they were a member.
The targetSize of the instance group manager is reduced by the number of instances deleted.  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapool.v1beta2 Index|gShell.Replicapool.v1beta2]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> DeleteInstances-GReplicapoolV1beta2InstanceGroupManagers -Project $SomeProjectStringObj -Zone $SomeZoneStringObj -InstanceGroupManager $SomeInstanceGroupManagerStringObj -Body (New-GReplicapoolInstanceGroupManagersDeleteInstancesRequestObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> DeleteInstances-GReplicapoolV1beta2InstanceGroupManagers -Project $SomeProjectStringObj -Zone $SomeZoneStringObj -InstanceGroupManager $SomeInstanceGroupManagerStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapool.v1beta2 Index|gShell.Replicapool.v1beta2]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -Body
An object of type Google.Apis.Replicapool.v1beta2.Data.InstanceGroupManagersDeleteInstancesRequest

```yaml
Type: InstanceGroupManagersDeleteInstancesRequest
Parameter Sets: WithBody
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

### -InstanceGroupManager
The name of the instance group manager.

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

### -Instances
Names of instances to delete.

Example: 'instance-foo', 'instance-bar'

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

### -Project
The Google Developers Console project name.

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

### -StandardQueryParams
The standard query parameters for this Api, created with New-GReplicapoolStandardQueryParameters or by creating a new object of type gShell.Replicapool.v1beta2.ReplicapoolStandardQueryParameters

```yaml
Type: ReplicapoolStandardQueryParameters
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
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Zone
The name of the zone in which the instance group manager resides.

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
<sub>[Back To Top](#topofpage) | [[gShell.Replicapool.v1beta2 Index|gShell.Replicapool.v1beta2]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### Google.Apis.Replicapool.v1beta2.Data.InstanceGroupManagersDeleteInstancesRequest
An object of type Google.Apis.Replicapool.v1beta2.Data.InstanceGroupManagersDeleteInstancesRequest

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
The name of the instance group manager.

### System.String
The Google Developers Console project name.

### System.String
The email account to be targeted by the service account.

### System.String
The name of the zone in which the instance group manager resides.  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapool.v1beta2 Index|gShell.Replicapool.v1beta2]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapool.v1beta2 Index|gShell.Replicapool.v1beta2]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapool.v1beta2 Index|gShell.Replicapool.v1beta2]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[AbandonInstances-GReplicapoolV1beta2InstanceGroupManagers]]  
[[Delete-GReplicapoolV1beta2InstanceGroupManagers]]  
[[Get-GReplicapoolV1beta2InstanceGroupManagers]]  
[[Insert-GReplicapoolV1beta2InstanceGroupManagers]]  
[[List-GReplicapoolV1beta2InstanceGroupManagers]]  
[[RecreateInstances-GReplicapoolV1beta2InstanceGroupManagers]]  
[[Resize-GReplicapoolV1beta2InstanceGroupManagers]]  
[[SetInstanceTemplate-GReplicapoolV1beta2InstanceGroupManagers]]  
[[SetTargetPools-GReplicapoolV1beta2InstanceGroupManagers]]

<sub>[Back To Top](#topofpage) | [[gShell.Replicapool.v1beta2 Index|gShell.Replicapool.v1beta2]] | [[API Modules Index|ModulesIndex]]</sub>



