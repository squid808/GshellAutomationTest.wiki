# Delete-GDeploymentManagerV2Deployments

## SYNOPSIS
Deletes a deployment and all of the resources in the deployment.

## SYNTAX

```
Delete-GDeploymentManagerV2Deployments [-Project] <String> [-Deployment] <String>
 [[-DeletePolicy] <DeletePolicyEnum>] [-StandardQueryParams <DeploymentManagerStandardQueryParameters>]
 [[-TargetUserEmail] <String>] [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Deletes a deployment and all of the resources in the deployment.

## EXAMPLES

### EXAMPLE 1
```
PS C:\> Delete-GDeploymentManagerV2Deployments -Project $SomeProjectStringObj -Deployment $SomeDeploymentStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

## PARAMETERS

### -DeletePolicy
Sets the policy to use for deleting resources.

```yaml
Type: DeletePolicyEnum
Parameter Sets: (All)
Aliases:
Accepted values: ABANDON, DELETE

Required: False
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Deployment
The name of the deployment for this request.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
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

### -Project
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
Position: 4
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

### Google.Apis.DeploymentManager.v2.DeploymentsResource.DeleteRequest.DeletePolicyEnum
Sets the policy to use for deleting resources.

### System.String
The name of the deployment for this request.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
The project ID for this request.

### System.String
The email account to be targeted by the service account.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

