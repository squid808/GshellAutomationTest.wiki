
# <a name="topofpage"></a> gShell.AndroidEnterprise.v1
## Description
Manages the deployment of apps to Android for Work users.

## Version: 1.322.1141-alpha01
This document is representative of gShell.AndroidEnterprise.v1 (version 1.322.1141-alpha01), which is based on version 1.32.2.1141 of the Google.Apis.AndroidEnterprise.v1 Client Library [available in Nuget](https://www.nuget.org/packages/Google.Apis.AndroidEnterprise.v1/1.32.2.1141).

## Installation
For installation, please visit [gShell.AndroidEnterprise.v1 in the PowerShell Gallery](https://www.powershellgallery.com/packages/gShell.AndroidEnterprise.v1/1.322.1141-alpha01).

# <a name="methodcmdlets"></a>Cmdlet Index
## <a name="Devices"></a>Devices
<dl>
  <dt>[[Get-GAndroidEnterpriseV1Devices]]</dt>    <dd>Retrieves the details of a device.</dd>
  <dt>[[GetState-GAndroidEnterpriseV1Devices]]</dt>    <dd>Retrieves whether a device's access to Google services is enabled or disabled.</dd>
  <dt>[[List-GAndroidEnterpriseV1Devices]]</dt>    <dd>Retrieves the IDs of all of a user's devices.</dd>
  <dt>[[Patch-GAndroidEnterpriseV1Devices]]</dt>    <dd>Updates the device policy.</dd>
  <dt>[[SetState-GAndroidEnterpriseV1Devices]]</dt>    <dd>Sets whether a device's access to Google services is enabled or disabled.</dd>
  <dt>[[Update-GAndroidEnterpriseV1Devices]]</dt>    <dd>Updates the device policy</dd>
</dl>

<sub>[Back To Top](#topofpage) | [[API Modules Index|ModulesIndex]]</sub>

## <a name="Enterprises"></a>Enterprises
<dl>
  <dt>[[AcknowledgeNotificationSet-GAndroidEnterpriseV1Enterprises]]</dt>    <dd>Acknowledges notifications that were received from Enterprises.</dd>
  <dt>[[CompleteSignup-GAndroidEnterpriseV1Enterprises]]</dt>    <dd>Completes the signup flow, by specifying the Completion token and Enterprise token.</dd>
  <dt>[[CreateWebToken-GAndroidEnterpriseV1Enterprises]]</dt>    <dd>Returns a unique token to access an embeddable UI.</dd>
  <dt>[[Delete-GAndroidEnterpriseV1Enterprises]]</dt>    <dd>Deletes the binding between the EMM and enterprise.</dd>
  <dt>[[Enroll-GAndroidEnterpriseV1Enterprises]]</dt>    <dd>Enrolls an enterprise with the calling EMM.</dd>
  <dt>[[GenerateSignupUrl-GAndroidEnterpriseV1Enterprises]]</dt>    <dd>Generates a sign-up URL.</dd>
  <dt>[[Get-GAndroidEnterpriseV1Enterprises]]</dt>    <dd>Retrieves the name and domain of an enterprise.</dd>
  <dt>[[GetAndroidDevicePolicyConfig-GAndroidEnterpriseV1Enterprises]]</dt>    <dd>Returns the Android Device Policy config resource.</dd>
  <dt>[[GetServiceAccount-GAndroidEnterpriseV1Enterprises]]</dt>    <dd>Returns a service account and credentials.</dd>
  <dt>[[GetStoreLayout-GAndroidEnterpriseV1Enterprises]]</dt>    <dd>Returns the store layout for the enterprise.</dd>
  <dt>[[Insert-GAndroidEnterpriseV1Enterprises]]</dt>    <dd>Establishes the binding between the EMM and an enterprise.</dd>
  <dt>[[List-GAndroidEnterpriseV1Enterprises]]</dt>    <dd>Looks up an enterprise by domain name.</dd>
  <dt>[[PullNotificationSet-GAndroidEnterpriseV1Enterprises]]</dt>    <dd>Pulls and returns a notification set for the enterprises associated with the service account authenticated for the request.</dd>
  <dt>[[SendTestPushNotification-GAndroidEnterpriseV1Enterprises]]</dt>    <dd>Sends a test notification to validate the EMM integration with the Google Cloud Pub/Sub service for this enterprise.</dd>
  <dt>[[SetAccount-GAndroidEnterpriseV1Enterprises]]</dt>    <dd>Sets the account that will be used to authenticate to the API as the enterprise.</dd>
  <dt>[[SetAndroidDevicePolicyConfig-GAndroidEnterpriseV1Enterprises]]</dt>    <dd>Sets the Android Device Policy config resource.</dd>
  <dt>[[SetStoreLayout-GAndroidEnterpriseV1Enterprises]]</dt>    <dd>Sets the store layout for the enterprise.</dd>
  <dt>[[Unenroll-GAndroidEnterpriseV1Enterprises]]</dt>    <dd>Unenrolls an enterprise from the calling EMM.</dd>
</dl>

<sub>[Back To Top](#topofpage) | [[API Modules Index|ModulesIndex]]</sub>

## <a name="Entitlements"></a>Entitlements
<dl>
  <dt>[[Delete-GAndroidEnterpriseV1Entitlements]]</dt>    <dd>Removes an entitlement to an app for a user.</dd>
  <dt>[[Get-GAndroidEnterpriseV1Entitlements]]</dt>    <dd>Retrieves details of an entitlement.</dd>
  <dt>[[List-GAndroidEnterpriseV1Entitlements]]</dt>    <dd>Lists all entitlements for the specified user.</dd>
  <dt>[[Patch-GAndroidEnterpriseV1Entitlements]]</dt>    <dd>Adds or updates an entitlement to an app for a user.</dd>
  <dt>[[Update-GAndroidEnterpriseV1Entitlements]]</dt>    <dd>Adds or updates an entitlement to an app for a user.</dd>
</dl>

<sub>[Back To Top](#topofpage) | [[API Modules Index|ModulesIndex]]</sub>

## <a name="Grouplicenses"></a>Grouplicenses
<dl>
  <dt>[[Get-GAndroidEnterpriseV1Grouplicenses]]</dt>    <dd>Retrieves details of an enterprise's group license for a product.</dd>
  <dt>[[List-GAndroidEnterpriseV1Grouplicenses]]</dt>    <dd>Retrieves IDs of all products for which the enterprise has a group license.</dd>
</dl>

<sub>[Back To Top](#topofpage) | [[API Modules Index|ModulesIndex]]</sub>

## <a name="Grouplicenseusers"></a>Grouplicenseusers
<dl>
  <dt>[[List-GAndroidEnterpriseV1Grouplicenseusers]]</dt>    <dd>Retrieves the IDs of the users who have been granted entitlements under the license.</dd>
</dl>

<sub>[Back To Top](#topofpage) | [[API Modules Index|ModulesIndex]]</sub>

## <a name="Installs"></a>Installs
<dl>
  <dt>[[Delete-GAndroidEnterpriseV1Installs]]</dt>    <dd>Requests to remove an app from a device.</dd>
  <dt>[[Get-GAndroidEnterpriseV1Installs]]</dt>    <dd>Retrieves details of an installation of an app on a device.</dd>
  <dt>[[List-GAndroidEnterpriseV1Installs]]</dt>    <dd>Retrieves the details of all apps installed on the specified device.</dd>
  <dt>[[Patch-GAndroidEnterpriseV1Installs]]</dt>    <dd>Requests to install the latest version of an app to a device.</dd>
  <dt>[[Update-GAndroidEnterpriseV1Installs]]</dt>    <dd>Requests to install the latest version of an app to a device.</dd>
</dl>

<sub>[Back To Top](#topofpage) | [[API Modules Index|ModulesIndex]]</sub>

## <a name="Managedconfigurationsfordevice"></a>Managedconfigurationsfordevice
<dl>
  <dt>[[Delete-GAndroidEnterpriseV1Managedconfigurationsfordevice]]</dt>    <dd>Removes a per-device managed configuration for an app for the specified device.</dd>
  <dt>[[Get-GAndroidEnterpriseV1Managedconfigurationsfordevice]]</dt>    <dd>Retrieves details of a per-device managed configuration.</dd>
  <dt>[[List-GAndroidEnterpriseV1Managedconfigurationsfordevice]]</dt>    <dd>Lists all the per-device managed configurations for the specified device.</dd>
  <dt>[[Patch-GAndroidEnterpriseV1Managedconfigurationsfordevice]]</dt>    <dd>Adds or updates a per-device managed configuration for an app for the specified device.</dd>
  <dt>[[Update-GAndroidEnterpriseV1Managedconfigurationsfordevice]]</dt>    <dd>Adds or updates a per-device managed configuration for an app for the specified device.</dd>
</dl>

<sub>[Back To Top](#topofpage) | [[API Modules Index|ModulesIndex]]</sub>

## <a name="Managedconfigurationsforuser"></a>Managedconfigurationsforuser
<dl>
  <dt>[[Delete-GAndroidEnterpriseV1Managedconfigurationsforuser]]</dt>    <dd>Removes a per-user managed configuration for an app for the specified user.</dd>
  <dt>[[Get-GAndroidEnterpriseV1Managedconfigurationsforuser]]</dt>    <dd>Retrieves details of a per-user managed configuration for an app for the specified user.</dd>
  <dt>[[List-GAndroidEnterpriseV1Managedconfigurationsforuser]]</dt>    <dd>Lists all the per-user managed configurations for the specified user.</dd>
  <dt>[[Patch-GAndroidEnterpriseV1Managedconfigurationsforuser]]</dt>    <dd>Adds or updates the managed configuration settings for an app for the specified user.</dd>
  <dt>[[Update-GAndroidEnterpriseV1Managedconfigurationsforuser]]</dt>    <dd>Adds or updates the managed configuration settings for an app for the specified user.</dd>
</dl>

<sub>[Back To Top](#topofpage) | [[API Modules Index|ModulesIndex]]</sub>

## <a name="Managedconfigurationssettings"></a>Managedconfigurationssettings
<dl>
  <dt>[[List-GAndroidEnterpriseV1Managedconfigurationssettings]]</dt>    <dd>Lists all the managed configurations settings for the specified app.</dd>
</dl>

<sub>[Back To Top](#topofpage) | [[API Modules Index|ModulesIndex]]</sub>

## <a name="Permissions"></a>Permissions
<dl>
  <dt>[[Get-GAndroidEnterpriseV1Permissions]]</dt>    <dd>Retrieves details of an Android app permission for display to an enterprise admin.</dd>
</dl>

<sub>[Back To Top](#topofpage) | [[API Modules Index|ModulesIndex]]</sub>

## <a name="Products"></a>Products
<dl>
  <dt>[[Approve-GAndroidEnterpriseV1Products]]</dt>    <dd>Approves the specified product and the relevant app permissions, if any.</dd>
  <dt>[[GenerateApprovalUrl-GAndroidEnterpriseV1Products]]</dt>    <dd>Generates a URL that can be rendered in an iframe to display the permissions (if any) of a product.</dd>
  <dt>[[Get-GAndroidEnterpriseV1Products]]</dt>    <dd>Retrieves details of a product for display to an enterprise admin.</dd>
  <dt>[[GetAppRestrictionsSchema-GAndroidEnterpriseV1Products]]</dt>    <dd>Retrieves the schema that defines the configurable properties for this product.</dd>
  <dt>[[GetPermissions-GAndroidEnterpriseV1Products]]</dt>    <dd>Retrieves the Android app permissions required by this app.</dd>
  <dt>[[List-GAndroidEnterpriseV1Products]]</dt>    <dd>Finds approved products that match a query, or all approved products if there is no query.</dd>
  <dt>[[Unapprove-GAndroidEnterpriseV1Products]]</dt>    <dd>Unapproves the specified product (and the relevant app permissions, if any)</dd>
</dl>

<sub>[Back To Top](#topofpage) | [[API Modules Index|ModulesIndex]]</sub>

## <a name="Serviceaccountkeys"></a>Serviceaccountkeys
<dl>
  <dt>[[Delete-GAndroidEnterpriseV1Serviceaccountkeys]]</dt>    <dd>Removes and invalidates the specified credentials for the service account associated with this enterprise.</dd>
  <dt>[[Insert-GAndroidEnterpriseV1Serviceaccountkeys]]</dt>    <dd>Generates new credentials for the service account associated with this enterprise.</dd>
  <dt>[[List-GAndroidEnterpriseV1Serviceaccountkeys]]</dt>    <dd>Lists all active credentials for the service account associated with this enterprise.</dd>
</dl>

<sub>[Back To Top](#topofpage) | [[API Modules Index|ModulesIndex]]</sub>

## <a name="Storelayoutclusters"></a>Storelayoutclusters
<dl>
  <dt>[[Delete-GAndroidEnterpriseV1Storelayoutclusters]]</dt>    <dd>Deletes a cluster.</dd>
  <dt>[[Get-GAndroidEnterpriseV1Storelayoutclusters]]</dt>    <dd>Retrieves details of a cluster.</dd>
  <dt>[[Insert-GAndroidEnterpriseV1Storelayoutclusters]]</dt>    <dd>Inserts a new cluster in a page.</dd>
  <dt>[[List-GAndroidEnterpriseV1Storelayoutclusters]]</dt>    <dd>Retrieves the details of all clusters on the specified page.</dd>
  <dt>[[Patch-GAndroidEnterpriseV1Storelayoutclusters]]</dt>    <dd>Updates a cluster.</dd>
  <dt>[[Update-GAndroidEnterpriseV1Storelayoutclusters]]</dt>    <dd>Updates a cluster.</dd>
</dl>

<sub>[Back To Top](#topofpage) | [[API Modules Index|ModulesIndex]]</sub>

## <a name="Storelayoutpages"></a>Storelayoutpages
<dl>
  <dt>[[Delete-GAndroidEnterpriseV1Storelayoutpages]]</dt>    <dd>Deletes a store page.</dd>
  <dt>[[Get-GAndroidEnterpriseV1Storelayoutpages]]</dt>    <dd>Retrieves details of a store page.</dd>
  <dt>[[Insert-GAndroidEnterpriseV1Storelayoutpages]]</dt>    <dd>Inserts a new store page.</dd>
  <dt>[[List-GAndroidEnterpriseV1Storelayoutpages]]</dt>    <dd>Retrieves the details of all pages in the store.</dd>
  <dt>[[Patch-GAndroidEnterpriseV1Storelayoutpages]]</dt>    <dd>Updates the content of a store page.</dd>
  <dt>[[Update-GAndroidEnterpriseV1Storelayoutpages]]</dt>    <dd>Updates the content of a store page.</dd>
</dl>

<sub>[Back To Top](#topofpage) | [[API Modules Index|ModulesIndex]]</sub>

## <a name="Users"></a>Users
<dl>
  <dt>[[Delete-GAndroidEnterpriseV1Users]]</dt>    <dd>Deleted an EMM-managed user.</dd>
  <dt>[[GenerateAuthenticationToken-GAndroidEnterpriseV1Users]]</dt>    <dd>Generates an authentication token which the device policy client can use to provision the given EMM-managed user account on a device.</dd>
  <dt>[[GenerateToken-GAndroidEnterpriseV1Users]]</dt>    <dd>Generates a token (activation code) to allow this user to configure their managed account in the Android Setup Wizard.</dd>
  <dt>[[Get-GAndroidEnterpriseV1Users]]</dt>    <dd>Retrieves a user's details.</dd>
  <dt>[[GetAvailableProductSet-GAndroidEnterpriseV1Users]]</dt>    <dd>Retrieves the set of products a user is entitled to access.</dd>
  <dt>[[Insert-GAndroidEnterpriseV1Users]]</dt>    <dd>Creates a new EMM-managed user.</dd>
  <dt>[[List-GAndroidEnterpriseV1Users]]</dt>    <dd>Looks up a user by primary email address.</dd>
  <dt>[[Patch-GAndroidEnterpriseV1Users]]</dt>    <dd>Updates the details of an EMM-managed user.</dd>
  <dt>[[RevokeDeviceAccess-GAndroidEnterpriseV1Users]]</dt>    <dd>Revokes access to all devices currently provisioned to the user.</dd>
  <dt>[[RevokeToken-GAndroidEnterpriseV1Users]]</dt>    <dd>Revokes a previously generated token (activation code) for the user.</dd>
  <dt>[[SetAvailableProductSet-GAndroidEnterpriseV1Users]]</dt>    <dd>Modifies the set of products that a user is entitled to access (referred to as whitelisted products).</dd>
  <dt>[[Update-GAndroidEnterpriseV1Users]]</dt>    <dd>Updates the details of an EMM-managed user.</dd>
</dl>

<sub>[Back To Top](#topofpage) | [[API Modules Index|ModulesIndex]]</sub>

## <a name="objectcmdlets"></a>New-Object Cmdlets  
These cmdlets provide easier access to objects you may need above.  
* [[New-GAndroidEnterpriseAdministratorObj]]  
* [[New-GAndroidEnterpriseAdministratorWebTokenSpecObj]]  
* [[New-GAndroidEnterpriseAndroidDevicePolicyConfigObj]]  
* [[New-GAndroidEnterpriseApprovalUrlInfoObj]]  
* [[New-GAndroidEnterpriseConfigurationVariablesObj]]  
* [[New-GAndroidEnterpriseDeviceObj]]  
* [[New-GAndroidEnterpriseDeviceStateObj]]  
* [[New-GAndroidEnterpriseEnterpriseAccountObj]]  
* [[New-GAndroidEnterpriseEnterpriseObj]]  
* [[New-GAndroidEnterpriseEntitlementObj]]  
* [[New-GAndroidEnterpriseInstallObj]]  
* [[New-GAndroidEnterpriseLocalizedTextObj]]  
* [[New-GAndroidEnterpriseManagedConfigurationObj]]  
* [[New-GAndroidEnterpriseManagedPropertyBundleObj]]  
* [[New-GAndroidEnterpriseManagedPropertyObj]]  
* [[New-GAndroidEnterprisePolicyObj]]  
* [[New-GAndroidEnterpriseProductPolicyObj]]  
* [[New-GAndroidEnterpriseProductsApproveRequestObj]]  
* [[New-GAndroidEnterpriseProductSetObj]]  
* [[New-GAndroidEnterpriseProductVisibilityObj]]  
* [[New-GAndroidEnterpriseServiceAccountKeyObj]]  
* [[New-GAndroidEnterpriseStoreClusterObj]]  
* [[New-GAndroidEnterpriseStoreLayoutObj]]  
* [[New-GAndroidEnterpriseStorePageObj]]  
* [[New-GAndroidEnterpriseUserObj]]  
* [[New-GAndroidEnterpriseVariableSetObj]]  

