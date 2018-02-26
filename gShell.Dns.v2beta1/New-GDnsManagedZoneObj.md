# <a name="topofpage"></a>New-GDnsManagedZoneObj
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
{{Fill in the Synopsis}}  
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v2beta1 Index|gShell.Dns.v2beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

```
New-GDnsManagedZoneObj [[-CreationTime] <String>] [[-Description] <String>] [[-DnsName] <String>]
 [[-DnssecConfig] <ManagedZoneDnsSecConfig>] [[-Id] <UInt64>] [[-Kind] <String>] [[-Name] <String>]
 [[-NameServerSet] <String>] [[-NameServers] <System.Collections.Generic.IList`1[System.String]>] [-WhatIf]
 [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v2beta1 Index|gShell.Dns.v2beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
{{Fill in the Description}}  
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v2beta1 Index|gShell.Dns.v2beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### Example 1
```powershell
PS C:\> {{ Add example code here }}
```

{{ Add example description here }}  
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v2beta1 Index|gShell.Dns.v2beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -CreationTime
The time that this resource was created on the server.
This is in RFC3339 text format.
Output only.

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

### -Description
A mutable string of at most 1024 characters associated with this resource for the user's convenience.
Has no effect on the managed zone's function.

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

### -DnsName
The DNS name of this managed zone, for instance 'example.com.'.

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

### -DnssecConfig
DNSSEC configuration.

```yaml
Type: ManagedZoneDnsSecConfig
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Id
Unique identifier for the resource; defined by the server (output only)

```yaml
Type: UInt64
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Kind
Identifies what kind of resource this is.
Value: the fixed string 'dns#managedZone'.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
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
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -NameServers
Delegate your managed_zone to these virtual name servers; defined by the server (output only)

```yaml
Type: System.Collections.Generic.IList`1[System.String]
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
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
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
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
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v2beta1 Index|gShell.Dns.v2beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### System.String
Google.Apis.Dns.v2beta1.Data.ManagedZoneDnsSecConfig
System.Nullable`1[[System.UInt64, mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089]]
System.Collections.Generic.IList`1[[System.String, mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089]]
  
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v2beta1 Index|gShell.Dns.v2beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS

### Google.Apis.Dns.v2beta1.Data.ManagedZone
  
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v2beta1 Index|gShell.Dns.v2beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES  
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v2beta1 Index|gShell.Dns.v2beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[]]

<sub>[Back To Top](#topofpage) | [[gShell.Dns.v2beta1 Index|gShell.Dns.v2beta1]] | [[API Modules Index|ModulesIndex]]</sub>
