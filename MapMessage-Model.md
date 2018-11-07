Customized MapMessage model

* Deleted continents ArrayList
* Deleted territories ArrayList
* Added Map object to accommodate continents and territories

Changed files are,
1. com.risk.model.MapMessage

Added and deleted the fields

2. com.risk.controller.MapController

Added MapMessage.setMap and MapMessage.getMap methods.

3. com.risk.view.UploadWindow

Changed get methods to get the continents and territories

4. com.risk.view.SelectMapWindow

Changed Map map = new Map(message.getMap().getContinents(), message.getMap().getTerritories());
to
Map map = message.getMap();

5. com.risk.tests.controller.MapControllerTests

Changed test conditions with the change
