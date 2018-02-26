# Delete-GReplicapoolV1beta1Pools

## SYNOPSIS
Deletes a replica pool.

## SYNTAX

### WithBody (Default)
```
Delete-GReplicapoolV1beta1Pools [-ProjectName] <String> [-Zone] <String> [-PoolName] <String>
 [-Body] <PoolsDeleteRequest> [-StandardQueryParams <ReplicapoolStandardQueryParameters>]
 [[-TargetUserEmail] <String>] [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
Delete-GReplicapoolV1beta1Pools [-ProjectName] <String> [-Zone] <String> [-PoolName] <String>
 [-AbandonInstances <System.Collections.Generic.IList`1[System.String]>]
 [-StandardQueryParams <ReplicapoolStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Deletes a replica pool.

## EXAMPLES

### EXAMPLE 1
```
PS C:\> Delete-GReplicapoolV1beta1Pools -ProjectName $SomeProjectNameStringObj -Zone $SomeZoneStringObj -PoolName $SomePoolNameStringObj -Body (New-GReplicapoolPoolsDeleteRequestObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> Delete-GReplicapoolV1beta1Pools -ProjectName $SomeProjectNameStringObj -Zone $SomeZoneStringObj -PoolName $SomePoolNameStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

## PARAMETERS

### -AbandonInstances
If there are instances you would like to keep, you can specify them here.
These instances won't be deleted, but the associated replica objects will be removed.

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

### -Body
An object of type Google.Apis.Replicapool.v1beta1.Data.PoolsDeleteRequest

```yaml
Type: PoolsDeleteRequest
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

### -PoolName
The name of the replica pool for this request.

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

### -ProjectName
The project ID for this replica pool.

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
The standard query parameters for this Api, created with New-GReplicapoolStandardQueryParameters or by creating a new object of type gShell.Replicapool.v1beta1.ReplicapoolStandardQueryParameters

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
The zone for this replica pool.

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

## INPUTS

### Google.Apis.Replicapool.v1beta1.Data.PoolsDeleteRequest
An object of type Google.Apis.Replicapool.v1beta1.Data.PoolsDeleteRequest

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
The name of the replica pool for this request.

### System.String
The project ID for this replica pool.

### System.String
The email account to be targeted by the service account.

### System.String
The zone for this replica pool.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

