# <a name="topofpage"></a>GetLinuxAccountViews-GCloudUserAccountsVm_betaLinux
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Retrieves a list of user accounts for an instance within a specific project.  
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

```
GetLinuxAccountViews-GCloudUserAccountsVm_betaLinux [-Project] <String> [-Zone] <String> [-Instance] <String>
 [[-Filter] <String>] [[-MaxResults] <Int64>] [[-OrderBy] <String>]
 [-StandardQueryParams <CloudUserAccountsStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Retrieves a list of user accounts for an instance within a specific project.  
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> GetLinuxAccountViews-GCloudUserAccountsVm_betaLinux -Project $SomeProjectStringObj -Zone $SomeZoneStringObj -Instance $SomeInstanceStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -Filter
Sets a filter expression for filtering listed resources, in the form filter={expression}.
Your {expression} must be in the format: field_name comparison_string literal_string.

The field_name is the name of the field you want to compare.
Only atomic field types are supported (string, number, boolean).
The comparison_string must be either eq (equals) or ne (not equals).
The literal_string is the string value to filter to.
The literal value must be valid for the type of field you are filtering by (string, number, boolean).
For string fields, the literal value is interpreted as a regular expression using RE2 syntax.
The literal value must match the entire field.

For example, to filter for instances that do not have a name of example-instance, you would use filter=name ne example-instance.

Compute Engine Beta API Only: If you use filtering in the Beta API, you can also filter on nested fields.
For example, you could filter on instances that have set the scheduling.automaticRestart field to true.
In particular, use filtering on nested fields to take advantage of instance labels to organize and filter results based on label values.

The Beta API also supports filtering on multiple expressions by providing each separate expression within parentheses.
For example, (scheduling.automaticRestart eq true) (zone eq us-central1-f).
Multiple expressions are treated as AND expressions, meaning that resources must match all expressions to pass the filters.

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
The fully-qualified URL of the virtual machine requesting the views.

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

### -MaxResults
The maximum number of results per page that should be returned.
If the number of available results is larger than maxResults, Compute Engine returns a nextPageToken that can be used to get the next page of results in subsequent list requests.

```yaml
Type: Int64
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -OrderBy
Sorts list results by a certain order.
By default, results are returned in alphanumerical order based on the resource name.

You can also sort results in descending order based on the creation timestamp using orderBy='creationTimestamp desc'.
This sorts results based on the creationTimestamp field in reverse chronological order (newest result first).
Use this to sort resources like operations so that the newest operation is returned first.

Currently, only sorting by name or creationTimestamp desc is supported.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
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
Position: 5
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
Position: 6
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Zone
Name of the zone for this request.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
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
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### System.String
Sets a filter expression for filtering listed resources, in the form filter={expression}.
Your {expression} must be in the format: field_name comparison_string literal_string.

The field_name is the name of the field you want to compare.
Only atomic field types are supported (string, number, boolean).
The comparison_string must be either eq (equals) or ne (not equals).
The literal_string is the string value to filter to.
The literal value must be valid for the type of field you are filtering by (string, number, boolean).
For string fields, the literal value is interpreted as a regular expression using RE2 syntax.
The literal value must match the entire field.

For example, to filter for instances that do not have a name of example-instance, you would use filter=name ne example-instance.

Compute Engine Beta API Only: If you use filtering in the Beta API, you can also filter on nested fields.
For example, you could filter on instances that have set the scheduling.automaticRestart field to true.
In particular, use filtering on nested fields to take advantage of instance labels to organize and filter results based on label values.

The Beta API also supports filtering on multiple expressions by providing each separate expression within parentheses.
For example, (scheduling.automaticRestart eq true) (zone eq us-central1-f).
Multiple expressions are treated as AND expressions, meaning that resources must match all expressions to pass the filters.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
The fully-qualified URL of the virtual machine requesting the views.

### System.Int64
The maximum number of results per page that should be returned.
If the number of available results is larger than maxResults, Compute Engine returns a nextPageToken that can be used to get the next page of results in subsequent list requests.

### System.String
Sorts list results by a certain order.
By default, results are returned in alphanumerical order based on the resource name.

You can also sort results in descending order based on the creation timestamp using orderBy='creationTimestamp desc'.
This sorts results based on the creationTimestamp field in reverse chronological order (newest result first).
Use this to sort resources like operations so that the newest operation is returned first.

Currently, only sorting by name or creationTimestamp desc is supported.

### System.String
Project ID for this request.

### System.String
The email account to be targeted by the service account.

### System.String
Name of the zone for this request.  
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[GetAuthorizedKeysView-GCloudUserAccountsVm_betaLinux]]

<sub>[Back To Top](#topofpage) | [[gShell.CloudUserAccounts.vm_beta Index|gShell.CloudUserAccounts.vm_beta]] | [[API Modules Index|ModulesIndex]]</sub>



