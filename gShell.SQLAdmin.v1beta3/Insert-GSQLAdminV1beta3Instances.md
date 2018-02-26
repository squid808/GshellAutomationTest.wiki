# Insert-GSQLAdminV1beta3Instances

## SYNOPSIS
Creates a new Cloud SQL instance.

## SYNTAX

### WithBody (Default)
```
Insert-GSQLAdminV1beta3Instances [-Project] <String> [-Body] <DatabaseInstance>
 [-StandardQueryParams <SQLAdminStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
Insert-GSQLAdminV1beta3Instances [-Project] <String> [-ConnectionName <String>] [-CurrentDiskSize <Int64>]
 [-DatabaseVersion <String>] [-Instance <String>] [-InstanceType <String>]
 [-IpAddresses <System.Collections.Generic.IList`1[Google.Apis.SQLAdmin.v1beta3.Data.IpMapping]>]
 [-Ipv6Address <String>] [-Kind <String>] [-MasterInstanceName <String>] [-MaxDiskSize <Int64>]
 [-DatabaseInstanceProject <String>] [-Region <String>]
 [-ReplicaNames <System.Collections.Generic.IList`1[System.String]>] [-ServerCaCert <SslCert>]
 [-ServiceAccountEmailAddress <String>] [-Settings <Settings>] [-State <String>]
 [-StandardQueryParams <SQLAdminStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Creates a new Cloud SQL instance.

## EXAMPLES

### EXAMPLE 1
```
PS C:\> Insert-GSQLAdminV1beta3Instances -Project $SomeProjectStringObj -Body (New-GSQLAdminDatabaseInstanceObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> Insert-GSQLAdminV1beta3Instances -Project $SomeProjectStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

## PARAMETERS

### -Body
An object of type Google.Apis.SQLAdmin.v1beta3.Data.DatabaseInstance

```yaml
Type: DatabaseInstance
Parameter Sets: WithBody
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ConnectionName
Connection name of the Cloud SQL instance used in connection strings.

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

### -CurrentDiskSize
The current disk usage of the instance in bytes.

```yaml
Type: Int64
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -DatabaseInstanceProject
The project ID of the project containing the Cloud SQL instance.
The Google apps domain is prefixed if applicable.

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

### -DatabaseVersion
The database engine type and version.
Can be MYSQL_5_5 or MYSQL_5_6.
Defaults to MYSQL_5_5.
The databaseVersion cannot be changed after instance creation.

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

### -Instance
Name of the Cloud SQL instance.
This does not include the project ID.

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

### -InstanceType
The instance type.
This can be one of the following.

CLOUD_SQL_INSTANCE: Regular Cloud SQL instance.

READ_REPLICA_INSTANCE: Cloud SQL instance acting as a read-replica.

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

### -IpAddresses
The assigned IP addresses for the instance.

```yaml
Type: System.Collections.Generic.IList`1[Google.Apis.SQLAdmin.v1beta3.Data.IpMapping]
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Ipv6Address
The IPv6 address assigned to the instance.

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
This is always sql#instance.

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

### -MasterInstanceName
The name of the instance which will act as master in the replication setup.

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

### -MaxDiskSize
The maximum disk size of the instance in bytes.

```yaml
Type: Int64
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Project
Project ID of the project to which the newly created Cloud SQL instances should belong.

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

### -Region
The geographical region.
Can be us-central, asia-east1 or europe-west1.
Defaults to us-central.
The region can not be changed after instance creation.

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

### -ReplicaNames
The replicas of the instance.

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

### -ServerCaCert
SSL configuration.

```yaml
Type: SslCert
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ServiceAccountEmailAddress
The service account email address assigned to the instance.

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

### -Settings
The user settings.

```yaml
Type: Settings
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -StandardQueryParams
The standard query parameters for this Api, created with New-GSQLAdminStandardQueryParameters or by creating a new object of type gShell.SQLAdmin.v1beta3.SQLAdminStandardQueryParameters

```yaml
Type: SQLAdminStandardQueryParameters
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -State
The current serving state of the Cloud SQL instance.
This can be one of the following.

RUNNABLE: The instance is running, or is ready to run when accessed.

SUSPENDED: The instance is not available, for example due to problems with billing.

PENDING_CREATE: The instance is being created.

MAINTENANCE: The instance is down for maintenance.

UNKNOWN_STATE: The state of the instance is unknown.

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

### -TargetUserEmail
The email account to be targeted by the service account.

```yaml
Type: String
Parameter Sets: (All)
Aliases: ServiceAccountTarget

Required: False
Position: 3
Default value: None
Accept pipeline input: False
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

### Google.Apis.SQLAdmin.v1beta3.Data.DatabaseInstance
An object of type Google.Apis.SQLAdmin.v1beta3.Data.DatabaseInstance

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
Project ID of the project to which the newly created Cloud SQL instances should belong.

### System.String
The email account to be targeted by the service account.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

