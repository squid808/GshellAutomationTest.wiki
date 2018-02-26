# <a name="topofpage"></a>Insert-GReplicapoolV1beta2InstanceGroupManagers
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Creates an instance group manager, as well as the instance group and the specified number of instances.  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapool.v1beta2 Index|gShell.Replicapool.v1beta2]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

### WithBody (Default)
```
Insert-GReplicapoolV1beta2InstanceGroupManagers [-Project] <String> [-Zone] <String> [-Size] <Int32>
 [-Body] <InstanceGroupManager> [-StandardQueryParams <ReplicapoolStandardQueryParameters>]
 [[-TargetUserEmail] <String>] [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
Insert-GReplicapoolV1beta2InstanceGroupManagers [-Project] <String> [-Zone] <String> [-Size] <Int32>
 [-AutoHealingPolicies <System.Collections.Generic.IList`1[Google.Apis.Replicapool.v1beta2.Data.ReplicaPoolAutoHealingPolicy]>]
 [-BaseInstanceName <String>] [-CreationTimestamp <String>] [-CurrentSize <Int32>] [-Description <String>]
 [-Fingerprint <String>] [-Group <String>] [-Id <UInt64>] [-InstanceTemplate <String>] [-Kind <String>]
 [-Name <String>] [-SelfLink <String>] [-TargetPools <System.Collections.Generic.IList`1[System.String]>]
 [-TargetSize <Int32>] [-StandardQueryParams <ReplicapoolStandardQueryParameters>]
 [[-TargetUserEmail] <String>] [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapool.v1beta2 Index|gShell.Replicapool.v1beta2]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Creates an instance group manager, as well as the instance group and the specified number of instances.  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapool.v1beta2 Index|gShell.Replicapool.v1beta2]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> Insert-GReplicapoolV1beta2InstanceGroupManagers -Project $SomeProjectStringObj -Zone $SomeZoneStringObj -Size $SomeSizeIntObj -Body (New-GReplicapoolInstanceGroupManagerObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> Insert-GReplicapoolV1beta2InstanceGroupManagers -Project $SomeProjectStringObj -Zone $SomeZoneStringObj -Size $SomeSizeIntObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapool.v1beta2 Index|gShell.Replicapool.v1beta2]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -AutoHealingPolicies
The autohealing policy for this managed instance group.
You can specify only one value.

```yaml
Type: System.Collections.Generic.IList`1[Google.Apis.Replicapool.v1beta2.Data.ReplicaPoolAutoHealingPolicy]
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -BaseInstanceName
The base instance name to use for instances in this group.
The value must be a valid RFC1035 name.
Supported characters are lowercase letters, numbers, and hyphens (-).
Instances are named by appending a hyphen and a random four-character string to the base instance name.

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
An object of type Google.Apis.Replicapool.v1beta2.Data.InstanceGroupManager

```yaml
Type: InstanceGroupManager
Parameter Sets: WithBody
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -CreationTimestamp
\[Output only\] The time the instance group manager was created, in RFC3339 text format.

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

### -CurrentSize
\[Output only\] The number of instances that currently exist and are a part of this group.
This includes instances that are starting but are not yet RUNNING, and instances that are in the process of being deleted or abandoned.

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

### -Description
An optional textual description of the instance group manager.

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

### -Fingerprint
\[Output only\] Fingerprint of the instance group manager.
This field is used for optimistic locking.
An up-to-date fingerprint must be provided in order to modify the Instance Group Manager resource.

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

### -Group
\[Output only\] The full URL of the instance group created by the manager.
This group contains all of the instances being managed, and cannot contain non-managed instances.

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

### -Id
\[Output only\] A server-assigned unique identifier for the resource.

```yaml
Type: UInt64
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -InstanceTemplate
The full URL to an instance template from which all new instances will be created.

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
\[Output only\] The resource type.
Always replicapool#instanceGroupManager.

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

### -Name
The name of the instance group manager.
Must be 1-63 characters long and comply with RFC1035.
Supported characters include lowercase letters, numbers, and hyphens.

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
\[Output only\] The fully qualified URL for this resource.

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

### -Size
Number of instances that should exist.

```yaml
Type: Int32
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

### -TargetPools
The full URL of all target pools to which new instances in the group are added.
Updating the target pool values does not affect existing instances.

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

### -TargetSize
\[Output only\] The number of instances that the manager is attempting to maintain.
Deleting or abandoning instances affects this number, as does resizing the group.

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

### Google.Apis.Replicapool.v1beta2.Data.InstanceGroupManager
An object of type Google.Apis.Replicapool.v1beta2.Data.InstanceGroupManager

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
The Google Developers Console project name.

### System.Int32
Number of instances that should exist.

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
[[DeleteInstances-GReplicapoolV1beta2InstanceGroupManagers]]  
[[Get-GReplicapoolV1beta2InstanceGroupManagers]]  
[[List-GReplicapoolV1beta2InstanceGroupManagers]]  
[[RecreateInstances-GReplicapoolV1beta2InstanceGroupManagers]]  
[[Resize-GReplicapoolV1beta2InstanceGroupManagers]]  
[[SetInstanceTemplate-GReplicapoolV1beta2InstanceGroupManagers]]  
[[SetTargetPools-GReplicapoolV1beta2InstanceGroupManagers]]

<sub>[Back To Top](#topofpage) | [[gShell.Replicapool.v1beta2 Index|gShell.Replicapool.v1beta2]] | [[API Modules Index|ModulesIndex]]</sub>



