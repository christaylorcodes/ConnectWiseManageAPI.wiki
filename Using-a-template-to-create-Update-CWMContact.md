We will start by pulling up the [Update-CWMTemplate](https://github.com/christaylorcodes/ConnectWiseManageAPI/blob/master/Templates/Update-CWMTemplate.ps1)
and, opening up the [API documentation](https://developer.connectwise.com/Products/Manage/REST#/Contacts/patchCompanyContactsById) for the endpoint we are working with.

We create a new file `Update-CWMContact.ps1` in the appropriate directory and, update the function name to match.
We then want to update the `<Endpoint>` to match the endpoint we are using.

![](https://i.imgur.com/eizrd9K.jpg)

```
function Update-CWMContact {
    [Diagnostics.CodeAnalysis.SuppressMessageAttribute('PSShouldProcess', '', Justification = 'Used by sub-function')]
    [CmdletBinding(SupportsShouldProcess, ConfirmImpact='Medium')]
    param(
        [Parameter(Mandatory=$true)]
        [Alias('contactId')]
        [int]$id,
        [Parameter(Mandatory=$true)]
        [validateset('add','replace','remove')]
        [string]$Operation,
        [Parameter(Mandatory=$true)]
        [string]$Path,
        [Parameter(Mandatory=$true)]
        $Value
    )

    $Endpoint = "/company/contacts/$($id)"
    return Invoke-CWMPatchMaster -Arguments $PsBoundParameters -Endpoint $Endpoint
}
```
Update enpoints are easy as the is nothing else that needs to be changed. This endpoint should be working now. Now we just need to [make documentation]()