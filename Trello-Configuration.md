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

Add the Trello Card label colors to the corresponding properties in `configuration/settings.yml`. For example:

```yaml
TRELLO_LABEL_PROJECT_COLOR: ["sky"]
TRELLO_LABEL_CUSTOMER_COLOR: ["green"]
TRELLO_LABEL_TEAM_COLOR: ["yellow"]
TRELLO_LABEL_CARD_TYPE_COLOR: ["red", "blue"]
```
