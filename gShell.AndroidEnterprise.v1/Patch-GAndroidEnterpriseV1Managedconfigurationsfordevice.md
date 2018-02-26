# <a name="topofpage"></a>Patch-GAndroidEnterpriseV1Managedconfigurationsfordevice
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Adds or updates a per-device managed configuration for an app for the specified device.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

### WithBody (Default)
```
Patch-GAndroidEnterpriseV1Managedconfigurationsfordevice [-EnterpriseId] <String> [-UserId] <String>
 [-DeviceId] <String> [-ManagedConfigurationForDeviceId] <String> [-Body] <ManagedConfiguration>
 [-StandardQueryParams <AndroidEnterpriseStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
Patch-GAndroidEnterpriseV1Managedconfigurationsfordevice [-EnterpriseId] <String> [-UserId] <String>
 [-DeviceId] <String> [-ManagedConfigurationForDeviceId] <String>
 [-ConfigurationVariables <ConfigurationVariables>] [-Kind <String>]
 [-ManagedProperty <System.Collections.Generic.IList`1[Google.Apis.AndroidEnterprise.v1.Data.ManagedProperty]>]
 [-ProductId <String>] [-StandardQueryParams <AndroidEnterpriseStandardQueryParameters>]
 [[-TargetUserEmail] <String>] [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Adds or updates a per-device managed configuration for an app for the specified device.
This method supports patch semantics.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> Patch-GAndroidEnterpriseV1Managedconfigurationsfordevice -EnterpriseId $SomeEnterpriseIdStringObj -UserId $SomeUserIdStringObj -DeviceId $SomeDeviceIdStringObj -ManagedConfigurationForDeviceId $SomeManagedConfigurationForDeviceIdStringObj -Body (New-GAndroidEnterpriseManagedConfigurationObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> Patch-GAndroidEnterpriseV1Managedconfigurationsfordevice -EnterpriseId $SomeEnterpriseIdStringObj -UserId $SomeUserIdStringObj -DeviceId $SomeDeviceIdStringObj -ManagedConfigurationForDeviceId $SomeManagedConfigurationForDeviceIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -Body
An object of type Google.Apis.AndroidEnterprise.v1.Data.ManagedConfiguration

```yaml
Type: ManagedConfiguration
Parameter Sets: WithBody
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ConfigurationVariables
Contains the ID of the managed configuration profile and the set of configuration variables (if any) defined for the user.

```yaml
Type: ConfigurationVariables
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -DeviceId
The Android ID of the device.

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

### -EnterpriseId
The ID of the enterprise.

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

### -GAuthId
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Kind
Identifies what kind of resource this is.
Value: the fixed string 'androidenterprise#managedConfiguration'.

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

### -ManagedConfigurationForDeviceId
The ID of the managed configuration (a product ID), e.g.
'app:com.google.android.gm'.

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

### -ManagedProperty
The set of managed properties for this configuration.

```yaml
Type: System.Collections.Generic.IList`1[Google.Apis.AndroidEnterprise.v1.Data.ManagedProperty]
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ProductId
The ID of the product that the managed configuration is for, e.g.
'app:com.google.android.gm'.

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
The standard query parameters for this Api, created with New-GAndroidEnterpriseStandardQueryParameters or by creating a new object of type gShell.AndroidEnterprise.v1.AndroidEnterpriseStandardQueryParameters

```yaml
Type: AndroidEnterpriseStandardQueryParameters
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

### -UserId
The ID of the user.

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
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### Google.Apis.AndroidEnterprise.v1.Data.ManagedConfiguration
An object of type Google.Apis.AndroidEnterprise.v1.Data.ManagedConfiguration

### System.String
The Android ID of the device.

### System.String
The ID of the enterprise.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
The ID of the managed configuration (a product ID), e.g.
'app:com.google.android.gm'.

### System.String
The email account to be targeted by the service account.

### System.String
The ID of the user.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[Delete-GAndroidEnterpriseV1Managedconfigurationsfordevice]]  
[[Get-GAndroidEnterpriseV1Managedconfigurationsfordevice]]  
[[List-GAndroidEnterpriseV1Managedconfigurationsfordevice]]  
[[Update-GAndroidEnterpriseV1Managedconfigurationsfordevice]]

<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>



