# <a name="topofpage"></a>New-GReplicapoolReplicaPoolAutoHealingPolicyObj
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
{{Fill in the Synopsis}}  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapool.v1beta2 Index|gShell.Replicapool.v1beta2]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

```
New-GReplicapoolReplicaPoolAutoHealingPolicyObj [[-ActionType] <String>] [[-HealthCheck] <String>] [-WhatIf]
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

### -ActionType
The action to perform when an instance becomes unhealthy.
Possible values are RECREATE or REBOOT.
RECREATE replaces an unhealthy instance with a new instance that is based on the instance template for this managed instance group.
REBOOT performs a soft reboot on an instance.
If the instance cannot reboot, the instance performs a hard restart.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -HealthCheck
The URL for the HealthCheck that signals autohealing.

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

### System.String
  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapool.v1beta2 Index|gShell.Replicapool.v1beta2]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS

### Google.Apis.Replicapool.v1beta2.Data.ReplicaPoolAutoHealingPolicy
  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapool.v1beta2 Index|gShell.Replicapool.v1beta2]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapool.v1beta2 Index|gShell.Replicapool.v1beta2]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[]]

<sub>[Back To Top](#topofpage) | [[gShell.Replicapool.v1beta2 Index|gShell.Replicapool.v1beta2]] | [[API Modules Index|ModulesIndex]]</sub>
