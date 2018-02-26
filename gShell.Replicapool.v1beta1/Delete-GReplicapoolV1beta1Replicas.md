# Delete-GReplicapoolV1beta1Replicas

## SYNOPSIS
Deletes a replica from the pool.

## SYNTAX

### WithBody (Default)
```
Delete-GReplicapoolV1beta1Replicas [-ProjectName] <String> [-Zone] <String> [-PoolName] <String>
 [-ReplicaName] <String> [-Body] <ReplicasDeleteRequest>
 [-StandardQueryParams <ReplicapoolStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
Delete-GReplicapoolV1beta1Replicas [-ProjectName] <String> [-Zone] <String> [-PoolName] <String>
 [-ReplicaName] <String> [-AbandonInstance <Boolean>]
 [-StandardQueryParams <ReplicapoolStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Deletes a replica from the pool.

## EXAMPLES

### EXAMPLE 1
```
PS C:\> Delete-GReplicapoolV1beta1Replicas -ProjectName $SomeProjectNameStringObj -Zone $SomeZoneStringObj -PoolName $SomePoolNameStringObj -ReplicaName $SomeReplicaNameStringObj -Body (New-GReplicapoolReplicasDeleteRequestObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> Delete-GReplicapoolV1beta1Replicas -ProjectName $SomeProjectNameStringObj -Zone $SomeZoneStringObj -PoolName $SomePoolNameStringObj -ReplicaName $SomeReplicaNameStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

## PARAMETERS

### -AbandonInstance
Whether the instance resource represented by this replica should be deleted or abandoned.
If abandoned, the replica will be deleted but the virtual machine instance will remain.
By default, this is set to false and the instance will be deleted along with the replica.

```yaml
Type: Boolean
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Body
An object of type Google.Apis.Replicapool.v1beta1.Data.ReplicasDeleteRequest

```yaml
Type: ReplicasDeleteRequest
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
The replica pool name for this request.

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
The project ID for this request.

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

### -ReplicaName
The name of the replica for this request.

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
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Zone
The zone where the replica lives.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 6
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

### Google.Apis.Replicapool.v1beta1.Data.ReplicasDeleteRequest
An object of type Google.Apis.Replicapool.v1beta1.Data.ReplicasDeleteRequest

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
The replica pool name for this request.

### System.String
The project ID for this request.

### System.String
The name of the replica for this request.

### System.String
The email account to be targeted by the service account.

### System.String
The zone where the replica lives.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

