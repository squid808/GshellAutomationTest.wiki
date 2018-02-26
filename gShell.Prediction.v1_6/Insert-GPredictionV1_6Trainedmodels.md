# Insert-GPredictionV1_6Trainedmodels

## SYNOPSIS
Train a Prediction API model.

## SYNTAX

### WithBody (Default)
```
Insert-GPredictionV1_6Trainedmodels [-Project] <String> [-Body] <Insert>
 [-StandardQueryParams <PredictionStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
Insert-GPredictionV1_6Trainedmodels [-Project] <String> [-Id <String>] [-ModelType <String>]
 [-SourceModel <String>] [-StorageDataLocation <String>] [-StoragePMMLLocation <String>]
 [-StoragePMMLModelLocation <String>]
 [-TrainingInstances <System.Collections.Generic.IList`1[Google.Apis.Prediction.v1_6.Data.Insert+TrainingInstancesData]>]
 [-Utility <System.Collections.Generic.IList`1[System.Collections.Generic.IDictionary`2[System.String,System.Nullable`1[System.Double]]]>]
 [-StandardQueryParams <PredictionStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Train a Prediction API model.

## EXAMPLES

### EXAMPLE 1
```
PS C:\> Insert-GPredictionV1_6Trainedmodels -Project $SomeProjectStringObj -Body (New-GPredictionInsertObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> Insert-GPredictionV1_6Trainedmodels -Project $SomeProjectStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

## PARAMETERS

### -Body
An object of type Google.Apis.Prediction.v1_6.Data.Insert

```yaml
Type: Insert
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

### -Id
The unique name for the predictive model.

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

### -ModelType
Type of predictive model (classification or regression).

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
The project associated with the model.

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

### -SourceModel
The Id of the model to be copied over.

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
The standard query parameters for this Api, created with New-GPredictionStandardQueryParameters or by creating a new object of type gShell.Prediction.v1_6.PredictionStandardQueryParameters

```yaml
Type: PredictionStandardQueryParameters
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -StorageDataLocation
Google storage location of the training data file.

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

### -StoragePMMLLocation
Google storage location of the preprocessing pmml file.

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

### -StoragePMMLModelLocation
Google storage location of the pmml model file.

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

### -TrainingInstances
Instances to train model on.

```yaml
Type: System.Collections.Generic.IList`1[Google.Apis.Prediction.v1_6.Data.Insert+TrainingInstancesData]
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Utility
A class weighting function, which allows the importance weights for class labels to be specified (Categorical models only).

```yaml
Type: System.Collections.Generic.IList`1[System.Collections.Generic.IDictionary`2[System.String,System.Nullable`1[System.Double]]]
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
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

### Google.Apis.Prediction.v1_6.Data.Insert
An object of type Google.Apis.Prediction.v1_6.Data.Insert

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
The project associated with the model.

### System.String
The email account to be targeted by the service account.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

