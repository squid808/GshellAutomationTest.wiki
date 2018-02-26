# List-GDeploymentManagerV2Manifests

## SYNOPSIS
Lists all manifests for a given deployment.

## SYNTAX

```
List-GDeploymentManagerV2Manifests [-Project] <String> [-Deployment] <String> [[-Filter] <String>]
 [[-MaxResults] <Int64>] [[-OrderBy] <String>]
 [-StandardQueryParams <DeploymentManagerStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Lists all manifests for a given deployment.

## EXAMPLES

### EXAMPLE 1
```
PS C:\> List-GDeploymentManagerV2Manifests -Project $SomeProjectStringObj -Deployment $SomeDeploymentStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

## PARAMETERS

### -Deployment
The name of the deployment for this request.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Filter
Sets a filter {expression} for filtering listed resources.
Your {expression} must be in the format: field_name comparison_string literal_string.

The field_name is the name of the field you want to compare.
Only atomic field types are supported (string, number, boolean).
The comparison_string must be either eq (equals) or ne (not equals).
The literal_string is the string value to filter to.
The literal value must be valid for the type of field you are filtering by (string, number, boolean).
For string fields, the literal value is interpreted as a regular expression using RE2 syntax.
The literal value must match the entire field.

For example, to filter for instances that do not have a name of example-instance, you would use name ne example-instance.

You can filter on nested fields.
For example, you could filter on instances that have set the scheduling.automaticRestart field to true.
Use filtering on nested fields to take advantage of labels to organize and search for results based on label values.

To filter on multiple expressions, provide each separate expression within parentheses.
For example, (scheduling.automaticRestart eq true) (zone eq us-central1-f).
Multiple expressions are treated as AND expressions, meaning that resources must match all expressions to pass the filters.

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

### -MaxResults
The maximum number of results per page that should be returned.
If the number of available results is larger than maxResults, Compute Engine returns a nextPageToken that can be used to get the next page of results in subsequent list requests.
Acceptable values are 0 to 500, inclusive.
(Default: 500)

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
The project ID for this request.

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
The standard query parameters for this Api, created with New-GDeploymentManagerStandardQueryParameters or by creating a new object of type gShell.DeploymentManager.v2.DeploymentManagerStandardQueryParameters

```yaml
Type: DeploymentManagerStandardQueryParameters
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

### System.String
The name of the deployment for this request.

### System.String
Sets a filter {expression} for filtering listed resources.
Your {expression} must be in the format: field_name comparison_string literal_string.

The field_name is the name of the field you want to compare.
Only atomic field types are supported (string, number, boolean).
The comparison_string must be either eq (equals) or ne (not equals).
The literal_string is the string value to filter to.
The literal value must be valid for the type of field you are filtering by (string, number, boolean).
For string fields, the literal value is interpreted as a regular expression using RE2 syntax.
The literal value must match the entire field.

For example, to filter for instances that do not have a name of example-instance, you would use name ne example-instance.

You can filter on nested fields.
For example, you could filter on instances that have set the scheduling.automaticRestart field to true.
Use filtering on nested fields to take advantage of labels to organize and search for results based on label values.

To filter on multiple expressions, provide each separate expression within parentheses.
For example, (scheduling.automaticRestart eq true) (zone eq us-central1-f).
Multiple expressions are treated as AND expressions, meaning that resources must match all expressions to pass the filters.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.Int64
The maximum number of results per page that should be returned.
If the number of available results is larger than maxResults, Compute Engine returns a nextPageToken that can be used to get the next page of results in subsequent list requests.
Acceptable values are 0 to 500, inclusive.
(Default: 500)

### System.String
Sorts list results by a certain order.
By default, results are returned in alphanumerical order based on the resource name.

You can also sort results in descending order based on the creation timestamp using orderBy='creationTimestamp desc'.
This sorts results based on the creationTimestamp field in reverse chronological order (newest result first).
Use this to sort resources like operations so that the newest operation is returned first.

Currently, only sorting by name or creationTimestamp desc is supported.

### System.String
The project ID for this request.

### System.String
The email account to be targeted by the service account.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

