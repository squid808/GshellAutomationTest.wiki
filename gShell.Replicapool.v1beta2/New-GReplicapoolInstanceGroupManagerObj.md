# <a name="topofpage"></a>New-GReplicapoolInstanceGroupManagerObj
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
{{Fill in the Synopsis}}  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapool.v1beta2 Index|gShell.Replicapool.v1beta2]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

```
New-GReplicapoolInstanceGroupManagerObj
 [[-AutoHealingPolicies] <System.Collections.Generic.IList`1[Google.Apis.Replicapool.v1beta2.Data.ReplicaPoolAutoHealingPolicy]>]
 [[-BaseInstanceName] <String>] [[-CreationTimestamp] <String>] [[-CurrentSize] <Int32>]
 [[-Description] <String>] [[-Fingerprint] <String>] [[-Group] <String>] [[-Id] <UInt64>]
 [[-InstanceTemplate] <String>] [[-Kind] <String>] [[-Name] <String>] [[-SelfLink] <String>]
 [[-TargetPools] <System.Collections.Generic.IList`1[System.String]>] [[-TargetSize] <Int32>] [-WhatIf]
 [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapool.v1beta2 Index|gShell.Replicapool.v1beta2]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
{{Fill in the Description}}  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapool.v1beta2 Index|gShell.Replicapool.v1beta2]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### Example 1
```powershell
PS C:\> {{ Add example code here }}
```

{{ Add example description here }}  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapool.v1beta2 Index|gShell.Replicapool.v1beta2]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -AutoHealingPolicies
The autohealing policy for this managed instance group.
You can specify only one value.

```yaml
Type: System.Collections.Generic.IList`1[Google.Apis.Replicapool.v1beta2.Data.ReplicaPoolAutoHealingPolicy]
Parameter Sets: (All)
Aliases:

Required: False
Position: 0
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
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -CreationTimestamp
\[Output only\] The time the instance group manager was created, in RFC3339 text format.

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

### -CurrentSize
\[Output only\] The number of instances that currently exist and are a part of this group.
This includes instances that are starting but are not yet RUNNING, and instances that are in the process of being deleted or abandoned.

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

### -Description
An optional textual description of the instance group manager.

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

### -Fingerprint
\[Output only\] Fingerprint of the instance group manager.
This field is used for optimistic locking.
An up-to-date fingerprint must be provided in order to modify the Instance Group Manager resource.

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

### -Group
\[Output only\] The full URL of the instance group created by the manager.
This group contains all of the instances being managed, and cannot contain non-managed instances.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Id
\[Output only\] A server-assigned unique identifier for the resource.

```yaml
Type: UInt64
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -InstanceTemplate
The full URL to an instance template from which all new instances will be created.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Kind
\[Output only\] The resource type.
Always replicapool#instanceGroupManager.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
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
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -SelfLink
\[Output only\] The fully qualified URL for this resource.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -TargetPools
The full URL of all target pools to which new instances in the group are added.
Updating the target pool values does not affect existing instances.

```yaml
Type: System.Collections.Generic.IList`1[System.String]
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -TargetSize
\[Output only\] The number of instances that the manager is attempting to maintain.
Deleting or abandoning instances affects this number, as does resizing the group.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 13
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

### System.Collections.Generic.IList`1[[Google.Apis.Replicapool.v1beta2.Data.ReplicaPoolAutoHealingPolicy, Google.Apis.Replicapool.v1beta2, Version=1.32.2.497, Culture=neutral, PublicKeyToken=4b01fa6e34db77ab]]
System.String
System.Nullable`1[[System.Int32, mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089]]
System.Nullable`1[[System.UInt64, mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089]]
System.Collections.Generic.IList`1[[System.String, mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089]]
  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapool.v1beta2 Index|gShell.Replicapool.v1beta2]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS

### Google.Apis.Replicapool.v1beta2.Data.InstanceGroupManager
  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapool.v1beta2 Index|gShell.Replicapool.v1beta2]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapool.v1beta2 Index|gShell.Replicapool.v1beta2]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[]]

<sub>[Back To Top](#topofpage) | [[gShell.Replicapool.v1beta2 Index|gShell.Replicapool.v1beta2]] | [[API Modules Index|ModulesIndex]]</sub>
