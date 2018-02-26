# <a name="topofpage"></a>Insert-GCloudUserAccountsVm_betaGroups
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Creates a Group resource in the specified project using the data included in the request.  
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

### WithBody (Default)
```
Insert-GCloudUserAccountsVm_betaGroups [-Project] <String> [-Body] <Group>
 [-StandardQueryParams <CloudUserAccountsStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
Insert-GCloudUserAccountsVm_betaGroups [-Project] <String> [-CreationTimestamp <String>]
 [-Description <String>] [-Id <UInt64>] [-Kind <String>]
 [-Members <System.Collections.Generic.IList`1[System.String]>] [-Name <String>] [-SelfLink <String>]
 [-StandardQueryParams <CloudUserAccountsStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Creates a Group resource in the specified project using the data included in the request.  
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> Insert-GCloudUserAccountsVm_betaGroups -Project $SomeProjectStringObj -Body (New-GCloudUserAccountsGroupObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> Insert-GCloudUserAccountsVm_betaGroups -Project $SomeProjectStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -Body
An object of type Google.Apis.CloudUserAccounts.vm_beta.Data.Group

```yaml
Type: Group
Parameter Sets: WithBody
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -CreationTimestamp
\[Output Only\] Creation timestamp in RFC3339 text format.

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
An optional textual description of the resource; provided by the client when the resource is created.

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

### -Id
\[Output Only\] Unique identifier for the resource; defined by the server.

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
\[Output Only\] Type of the resource.
Always clouduseraccounts#group for groups.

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

### -Members
\[Output Only\] A list of URLs to User resources who belong to the group.
Users may only be members of groups in the same project.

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

### -Name
Name of the resource; provided by the client when the resource is created.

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
Project ID for this request.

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

### -SelfLink
\[Output Only\] Server defined URL for the resource.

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

### -StandardQueryParams
The standard query parameters for this Api, created with New-GCloudUserAccountsStandardQueryParameters or by creating a new object of type gShell.CloudUserAccounts.vm_beta.CloudUserAccountsStandardQueryParameters

```yaml
Type: CloudUserAccountsStandardQueryParameters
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
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### Google.Apis.CloudUserAccounts.vm_beta.Data.Group
An object of type Google.Apis.CloudUserAccounts.vm_beta.Data.Group

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
Project ID for this request.

### System.String
The email account to be targeted by the service account.  
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[AddMember-GCloudUserAccountsVm_betaGroups]]  
[[Delete-GCloudUserAccountsVm_betaGroups]]  
[[Get-GCloudUserAccountsVm_betaGroups]]  
[[List-GCloudUserAccountsVm_betaGroups]]  
[[RemoveMember-GCloudUserAccountsVm_betaGroups]]

<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>



