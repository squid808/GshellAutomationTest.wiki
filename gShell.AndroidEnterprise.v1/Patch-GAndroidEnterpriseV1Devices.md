# <a name="topofpage"></a>Patch-GAndroidEnterpriseV1Devices
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Updates the device policy.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

### WithBody (Default)
```
Patch-GAndroidEnterpriseV1Devices [-EnterpriseId] <String> [-UserId] <String> [-DeviceId] <String>
 [[-UpdateMask] <String>] [-Body] <Device> [-StandardQueryParams <AndroidEnterpriseStandardQueryParameters>]
 [[-TargetUserEmail] <String>] [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
Patch-GAndroidEnterpriseV1Devices [-EnterpriseId] <String> [-UserId] <String> [-DeviceId] <String>
 [[-UpdateMask] <String>] [-AndroidId <String>] [-Kind <String>] [-ManagementType <String>] [-Policy <Policy>]
 [-StandardQueryParams <AndroidEnterpriseStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Updates the device policy.
This method supports patch semantics.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> Patch-GAndroidEnterpriseV1Devices -EnterpriseId $SomeEnterpriseIdStringObj -UserId $SomeUserIdStringObj -DeviceId $SomeDeviceIdStringObj -Body (New-GAndroidEnterpriseDeviceObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> Patch-GAndroidEnterpriseV1Devices -EnterpriseId $SomeEnterpriseIdStringObj -UserId $SomeUserIdStringObj -DeviceId $SomeDeviceIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -AndroidId
The Google Play Services Android ID for the device encoded as a lowercase hex string.
For example, '123456789abcdef0'.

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

### -Body
An object of type Google.Apis.AndroidEnterprise.v1.Data.Device

```yaml
Type: Device
Parameter Sets: WithBody
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -DeviceId
The ID of the device.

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
Value: the fixed string 'androidenterprise#device'.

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

### -ManagementType
Identifies the extent to which the device is controlled by a managed Google Play EMM in various deployment configurations.

Possible values include:

- 'managedDevice', a device that has the EMM's device policy controller (DPC) as the device owner.
- 'managedProfile', a device that has a profile managed by the DPC (DPC is profile owner) in addition to a separate, personal profile that is unavailable to the DPC.
- 'containerApp', no longer used (deprecated).
- 'unmanagedProfile', a device that has been allowed (by the domain's admin, using the Admin Console to enable the privilege) to use managed Google Play, but the profile is itself not owned by a DPC.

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

### -Policy
The policy enforced on the device.

```yaml
Type: Policy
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
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -UpdateMask
Mask that identifies which fields to update.
If not set, all modifiable fields will be modified.

When set in a query parameter, this field should be specified as updateMask=\<field1\>,\<field2\>,...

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

### Google.Apis.AndroidEnterprise.v1.Data.Device
An object of type Google.Apis.AndroidEnterprise.v1.Data.Device

### System.String
The ID of the device.

### System.String
The ID of the enterprise.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
The email account to be targeted by the service account.

### System.String
Mask that identifies which fields to update.
If not set, all modifiable fields will be modified.

When set in a query parameter, this field should be specified as updateMask=\<field1\>,\<field2\>,...

### System.String
The ID of the user.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[Get-GAndroidEnterpriseV1Devices]]  
[[GetState-GAndroidEnterpriseV1Devices]]  
[[List-GAndroidEnterpriseV1Devices]]  
[[SetState-GAndroidEnterpriseV1Devices]]  
[[Update-GAndroidEnterpriseV1Devices]]

<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>



