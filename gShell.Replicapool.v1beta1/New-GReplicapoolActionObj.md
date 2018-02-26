# New-GReplicapoolActionObj

## SYNOPSIS
{{Fill in the Synopsis}}

## SYNTAX

```
New-GReplicapoolActionObj [[-Commands] <System.Collections.Generic.IList`1[System.String]>]
 [[-EnvVariables] <System.Collections.Generic.IList`1[Google.Apis.Replicapool.v1beta1.Data.EnvVariable]>]
 [[-TimeoutMilliSeconds] <Int32>] [-WhatIf] [-Confirm] [<CommonParameters>]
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

### -Commands
A list of commands to run, one per line.
If any command fails, the whole action is considered a failure and no further actions are run.
This also marks the virtual machine or replica as a failure.

```yaml
Type: System.Collections.Generic.IList`1[System.String]
Parameter Sets: (All)
Aliases:

Required: False
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -EnvVariables
A list of environment variables to use for the commands in this action.

```yaml
Type: System.Collections.Generic.IList`1[Google.Apis.Replicapool.v1beta1.Data.EnvVariable]
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -TimeoutMilliSeconds
If an action's commands on a particular replica do not finish in the specified timeoutMilliSeconds, the replica is considered to be in a FAILING state.
No efforts are made to stop any processes that were spawned or created as the result of running the action's commands.
The default is the max allowed value, 1 hour (i.e.
3600000 milliseconds).

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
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

### System.Collections.Generic.IList`1[[System.String, mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089]]
System.Collections.Generic.IList`1[[Google.Apis.Replicapool.v1beta1.Data.EnvVariable, Google.Apis.Replicapool.v1beta1, Version=1.32.2.497, Culture=neutral, PublicKeyToken=4b01fa6e34db77ab]]
System.Nullable`1[[System.Int32, mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089]]


## OUTPUTS

### Google.Apis.Replicapool.v1beta1.Data.Action


## NOTES

## RELATED LINKS
