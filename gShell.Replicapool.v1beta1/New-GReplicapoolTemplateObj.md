# New-GReplicapoolTemplateObj

## SYNOPSIS
{{Fill in the Synopsis}}

## SYNTAX

```
New-GReplicapoolTemplateObj [[-Action] <Action>]
 [[-HealthChecks] <System.Collections.Generic.IList`1[Google.Apis.Replicapool.v1beta1.Data.HealthCheck]>]
 [[-Version] <String>] [[-VmParams] <VmParams>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
{{Fill in the Description}}

## EXAMPLES

### Example 1
```powershell
PS C:\> {{ Add example code here }}
```

{{ Add example description here }}

## PARAMETERS

### -Action
An action to run during initialization of your replicas.
An action is run as shell commands which are executed one after the other in the same bash shell, so any state established by one command is inherited by later commands.

```yaml
Type: Action
Parameter Sets: (All)
Aliases:

Required: False
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -HealthChecks
A list of HTTP Health Checks to configure for this replica pool and all virtual machines in this replica pool.

```yaml
Type: System.Collections.Generic.IList`1[Google.Apis.Replicapool.v1beta1.Data.HealthCheck]
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Version
A free-form string describing the version of this template.
You can provide any versioning string you would like.
For example, version1 or template-v1.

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

### -VmParams
The virtual machine parameters to use for creating replicas.
You can define settings such as the machine type and the image of replicas in this pool.
This is required if replica type is SMART_VM.

```yaml
Type: VmParams
Parameter Sets: (All)
Aliases:

Required: False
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

### Google.Apis.Replicapool.v1beta1.Data.Action
System.Collections.Generic.IList`1[[Google.Apis.Replicapool.v1beta1.Data.HealthCheck, Google.Apis.Replicapool.v1beta1, Version=1.32.2.497, Culture=neutral, PublicKeyToken=4b01fa6e34db77ab]]
System.String
Google.Apis.Replicapool.v1beta1.Data.VmParams


## OUTPUTS

### Google.Apis.Replicapool.v1beta1.Data.Template


## NOTES

## RELATED LINKS
