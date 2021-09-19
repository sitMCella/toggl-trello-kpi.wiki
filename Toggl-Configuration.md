# Toggl Configuration

The application has an integration with Toggl for retrieving the entries.

## Create a Toggl Track Workspace

After logging into Toggl, create a new Toggl Workspace.

## Create Entries in Toggl Track

Create the Toggl entries in the Toggl Track Workspace. The current version of the application does not make use of the Toggl Track tags.

## Configure the application

The file `configuration/settings.yml` contains the application configurations.

### Configure the Toggl API Token

The Toggl API Token can be retrieved from the user profile settings in Toggl.

Add the Toggl API Token to the property "TOGGL_API_TOKEN" in `configuration/settings.yml`.

Run the following curl command in order to retrieve the user workspaces in Toggl:
```sh
curl -v -u {Toggl_API_Token}:api_token -H "accept: application/json" -X GET https://api.track.toggl.com/api/v8/workspaces | jq '.'
```
