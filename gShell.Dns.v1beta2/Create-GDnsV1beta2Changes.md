# Create-GDnsV1beta2Changes

## SYNOPSIS
Atomically update the ResourceRecordSet collection.

## SYNTAX

### WithBody (Default)
```
Create-GDnsV1beta2Changes [-Project] <String> [-ManagedZone] <String> [[-ClientOperationId] <String>]
 [-Body] <Change> [-StandardQueryParams <DnsStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
Create-GDnsV1beta2Changes [-Project] <String> [-ManagedZone] <String> [[-ClientOperationId] <String>]
 [-Additions <System.Collections.Generic.IList`1[Google.Apis.Dns.v1beta2.Data.ResourceRecordSet]>]
 [-Deletions <System.Collections.Generic.IList`1[Google.Apis.Dns.v1beta2.Data.ResourceRecordSet]>]
 [-Id <String>] [-IsServing <Boolean>] [-Kind <String>] [-StartTime <String>] [-Status <String>]
 [-StandardQueryParams <DnsStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Atomically update the ResourceRecordSet collection.

## EXAMPLES

### EXAMPLE 1
```
PS C:\> Create-GDnsV1beta2Changes -Project $SomeProjectStringObj -ManagedZone $SomeManagedZoneStringObj -Body (New-GDnsChangeObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> Create-GDnsV1beta2Changes -Project $SomeProjectStringObj -ManagedZone $SomeManagedZoneStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

## PARAMETERS

### -Additions
Which ResourceRecordSets to add?

```yaml
Type: System.Collections.Generic.IList`1[Google.Apis.Dns.v1beta2.Data.ResourceRecordSet]
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Body
An object of type Google.Apis.Dns.v1beta2.Data.Change

```yaml
Type: Change
Parameter Sets: WithBody
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ClientOperationId
For mutating operation requests only.
An optional identifier specified by the client.
Must be unique for operation resources in the Operations collection.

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

### -Deletions
Which ResourceRecordSets to remove?
Must match existing data exactly.

```yaml
Type: System.Collections.Generic.IList`1[Google.Apis.Dns.v1beta2.Data.ResourceRecordSet]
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
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Id
Unique identifier for the resource; defined by the server (output only).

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

### -IsServing
If the DNS queries for the zone will be served.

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

### -Kind
Identifies what kind of resource this is.
Value: the fixed string 'dns#change'.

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

### -ManagedZone
Identifies the managed zone addressed by this request.
Can be the managed zone name or id.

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

### -Project
Identifies the project addressed by this request.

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
The standard query parameters for this Api, created with New-GDnsStandardQueryParameters or by creating a new object of type gShell.Dns.v1beta2.DnsStandardQueryParameters

```yaml
Type: DnsStandardQueryParameters
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -StartTime
The time that this operation was started by the server (output only).
This is in RFC3339 text format.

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

### -Status
Status of the operation (output only).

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
Position: 5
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

### Google.Apis.Dns.v1beta2.Data.Change
An object of type Google.Apis.Dns.v1beta2.Data.Change

### System.String
For mutating operation requests only.
An optional identifier specified by the client.
Must be unique for operation resources in the Operations collection.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
Identifies the managed zone addressed by this request.
Can be the managed zone name or id.

### System.String
Identifies the project addressed by this request.

### System.String
The email account to be targeted by the service account.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

