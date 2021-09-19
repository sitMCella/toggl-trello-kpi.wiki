# Trello Configuration

The application has an integration with Trello for retrieving the cards and the labels for each card.

## Create a Trello Board

After logging in Trello, the first step of the configuration is the creation of a new Trello Board. The Trello Board can be placed in a new Workspace or in an existent Workspace.

## Create and Configure the Cards

After the creation of the Trello Board, you can start creating the Cards. The following is an example of a Trello Board with some Cards:

![Trello Board](https://github.com/sitMCella/toggl-trello-kpi/wiki/images/Trello_Board.png)

Each card must have the following label types:
* Project
* Customer
* Team
* Type

Each one of the label type is defined by one or more labels grouped by colour. You can use one or more colours for each label type.

The following is an example of Card and labels:

![Trello Board](https://github.com/sitMCella/toggl-trello-kpi/wiki/images/Trello_Card_Labels_01.png)

The following is another example of Card and labels. Notice that the colour of the "Type" label is blue in this second example:

![Trello Board](https://github.com/sitMCella/toggl-trello-kpi/wiki/images/Trello_Card_Labels_02.png)

## Configure the application

The file `configuration/settings.yml` contains the application configurations.

### Configure the Trello Keys

Generate the Trello App Key from the web page:
 `https://trello.com/app-key`

Add the Trello App Key to the property "TRELLO_APP_KEY" in `configuration/settings.yml`.

Generate the API Token for the application from the web page:
```http
https://trello.com/1/authorize?key=<Trello_App_Key>&name=my_api_key&expiration=30days&response_type=token
```

Add the Trello API Token to the property "TRELLO_API_TOKEN" in `configuration/settings.yml`.

Run the following curl command to test the REST API call:

```sh
curl -H "accept: application/json" -X GET "https://api.trello.com/1/members/me/boards?key={Trello_App_Key}&token={Trello_Token}" | jq '.'
```

Run the following curl command in order to retrieve the list of boards from Trello:

```sh
curl -H "accept: application/json" -X GET "https://api.trello.com/1/members/me/boards?fields=name,url&key={Trello_App_Key}&token={Trello_Token}" | jq '.'
```

Get the ID of the Board from the output of the last curl command.

Add the Board ID to the property "TRELLO_BOARD_ID" in `configuration/settings.yml`.

### Configure the Trello Labels

Add the Trello Card label colors to the corresponding properties in `configuration/settings.yml`. For example:

```yaml
TRELLO_LABEL_PROJECT_COLOR: ["sky"]
TRELLO_LABEL_CUSTOMER_COLOR: ["green"]
TRELLO_LABEL_TEAM_COLOR: ["yellow"]
TRELLO_LABEL_CARD_TYPE_COLOR: ["red", "blue"]
```
