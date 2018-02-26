# <a name="topofpage"></a>Lease-GTaskqueueV1beta1Tasks
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Lease 1 or more tasks from a TaskQueue.  
<sub>[Back To Top](#topofpage) | [[gShell.Taskqueue.v1beta1 Index|gShell.Taskqueue.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

```
Lease-GTaskqueueV1beta1Tasks [-Project] <String> [-Taskqueue] <String> [-NumTasks] <Int32> [-LeaseSecs] <Int32>
 [-StandardQueryParams <TaskqueueStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.Taskqueue.v1beta1 Index|gShell.Taskqueue.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Lease 1 or more tasks from a TaskQueue.  
<sub>[Back To Top](#topofpage) | [[gShell.Taskqueue.v1beta1 Index|gShell.Taskqueue.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> Lease-GTaskqueueV1beta1Tasks -Project $SomeProjectStringObj -Taskqueue $SomeTaskqueueStringObj -NumTasks $SomeNumTasksIntObj -LeaseSecs $SomeLeaseSecsIntObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.Taskqueue.v1beta1 Index|gShell.Taskqueue.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -GAuthId
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 0
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -LeaseSecs
The lease in seconds.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -NumTasks
The number of tasks to lease.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Project
The project under which the queue lies.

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
The standard query parameters for this Api, created with New-GTaskqueueStandardQueryParameters or by creating a new object of type gShell.Taskqueue.v1beta1.TaskqueueStandardQueryParameters

```yaml
Type: TaskqueueStandardQueryParameters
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

### -Taskqueue
The taskqueue to lease a task from.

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
<sub>[Back To Top](#topofpage) | [[gShell.Taskqueue.v1beta1 Index|gShell.Taskqueue.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.Int32
The lease in seconds.

### System.Int32
The number of tasks to lease.

### System.String
The project under which the queue lies.

### System.String
The email account to be targeted by the service account.

### System.String
The taskqueue to lease a task from.  
<sub>[Back To Top](#topofpage) | [[gShell.Taskqueue.v1beta1 Index|gShell.Taskqueue.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.Taskqueue.v1beta1 Index|gShell.Taskqueue.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.Taskqueue.v1beta1 Index|gShell.Taskqueue.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[Delete-GTaskqueueV1beta1Tasks]]  
[[Get-GTaskqueueV1beta1Tasks]]  
[[List-GTaskqueueV1beta1Tasks]]

<sub>[Back To Top](#topofpage) | [[gShell.Taskqueue.v1beta1 Index|gShell.Taskqueue.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>



