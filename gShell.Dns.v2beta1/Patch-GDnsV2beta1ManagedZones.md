# <a name="topofpage"></a>Patch-GDnsV2beta1ManagedZones
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Update an existing ManagedZone.  
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v2beta1 Index|gShell.Dns.v2beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

### WithBody (Default)
```
Patch-GDnsV2beta1ManagedZones [-Project] <String> [-ManagedZone] <String> [[-ClientOperationId] <String>]
 [-Body] <ManagedZone> [-StandardQueryParams <DnsStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
Patch-GDnsV2beta1ManagedZones [-Project] <String> [-ManagedZone] <String> [[-ClientOperationId] <String>]
 [-CreationTime <String>] [-Description <String>] [-DnsName <String>] [-DnssecConfig <ManagedZoneDnsSecConfig>]
 [-Id <UInt64>] [-Kind <String>] [-Name <String>] [-NameServerSet <String>]
 [-NameServers <System.Collections.Generic.IList`1[System.String]>]
 [-StandardQueryParams <DnsStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v2beta1 Index|gShell.Dns.v2beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Update an existing ManagedZone.
This method supports patch semantics.  
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v2beta1 Index|gShell.Dns.v2beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> Patch-GDnsV2beta1ManagedZones -Project $SomeProjectStringObj -ManagedZone $SomeManagedZoneStringObj -Body (New-GDnsManagedZoneObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> Patch-GDnsV2beta1ManagedZones -Project $SomeProjectStringObj -ManagedZone $SomeManagedZoneStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v2beta1 Index|gShell.Dns.v2beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -Body
An object of type Google.Apis.Dns.v2beta1.Data.ManagedZone

```yaml
Type: ManagedZone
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

### -CreationTime
The time that this resource was created on the server.
This is in RFC3339 text format.
Output only.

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

### -Description
A mutable string of at most 1024 characters associated with this resource for the user's convenience.
Has no effect on the managed zone's function.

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

### -DnsName
The DNS name of this managed zone, for instance 'example.com.'.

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

### -DnssecConfig
DNSSEC configuration.

```yaml
Type: ManagedZoneDnsSecConfig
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
Unique identifier for the resource; defined by the server (output only)

```yaml
Type: UInt64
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
Value: the fixed string 'dns#managedZone'.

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

### -Name
User assigned name for this resource.
Must be unique within the project.
The name must be 1-63 characters long, must begin with a letter, end with a letter or digit, and only contain lowercase letters, digits or dashes.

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

### -NameServers
Delegate your managed_zone to these virtual name servers; defined by the server (output only)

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

### -NameServerSet
Optionally specifies the NameServerSet for this ManagedZone.
A NameServerSet is a set of DNS name servers that all host the same ManagedZones.
Most users will leave this field unset.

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
The standard query parameters for this Api, created with New-GDnsStandardQueryParameters or by creating a new object of type gShell.Dns.v2beta1.DnsStandardQueryParameters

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
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v2beta1 Index|gShell.Dns.v2beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### Google.Apis.Dns.v2beta1.Data.ManagedZone
An object of type Google.Apis.Dns.v2beta1.Data.ManagedZone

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
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v2beta1 Index|gShell.Dns.v2beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v2beta1 Index|gShell.Dns.v2beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v2beta1 Index|gShell.Dns.v2beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[Create-GDnsV2beta1ManagedZones]]  
[[Delete-GDnsV2beta1ManagedZones]]  
[[Get-GDnsV2beta1ManagedZones]]  
[[List-GDnsV2beta1ManagedZones]]  
[[Update-GDnsV2beta1ManagedZones]]

<sub>[Back To Top](#topofpage) | [[gShell.Dns.v2beta1 Index|gShell.Dns.v2beta1]] | [[API Modules Index|ModulesIndex]]</sub>



