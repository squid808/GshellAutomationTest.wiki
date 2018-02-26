# New-GReplicapoolNetworkInterfaceObj

## SYNOPSIS
{{Fill in the Synopsis}}

## SYNTAX

```
New-GReplicapoolNetworkInterfaceObj
 [[-AccessConfigs] <System.Collections.Generic.IList`1[Google.Apis.Replicapool.v1beta1.Data.AccessConfig]>]
 [[-Network] <String>] [[-NetworkIp] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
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

### -AccessConfigs
An array of configurations for this interface.
This specifies how this interface is configured to interact with other network services.

```yaml
Type: System.Collections.Generic.IList`1[Google.Apis.Replicapool.v1beta1.Data.AccessConfig]
Parameter Sets: (All)
Aliases:

Required: False
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Network
Name the Network resource to which this interface applies.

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

### -NetworkIp
An optional IPV4 internal network address to assign to the instance for this network interface.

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

### System.Collections.Generic.IList`1[[Google.Apis.Replicapool.v1beta1.Data.AccessConfig, Google.Apis.Replicapool.v1beta1, Version=1.32.2.497, Culture=neutral, PublicKeyToken=4b01fa6e34db77ab]]
System.String


## OUTPUTS

### Google.Apis.Replicapool.v1beta1.Data.NetworkInterface


## NOTES

## RELATED LINKS
