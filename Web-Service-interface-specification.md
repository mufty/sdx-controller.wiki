**(DRAFT WIP)**

# This is a specification for the web service component.

This component will run as an instance of HttpConnector and is optional. It will create REST endpoints for all configured devices so they can be accessed from the outside. These services will provide all the methods the framework has so SET/GET/CALL and any methods added in the future. The endpoints are created based on the configuration given for each device mapping.

The component is fully configurable as any other component so it has properties a configurable root path and port at least. There is a possibility for the users to create own http interface if they need to.

For example let's say that we have a device mapped like this:

    "mappings" : {
        "/system/devices/td-1": "/iot/telescopes/palo-alto"
    }

The web interface component will automatically pick up this mapping and create a POST only endpoint with an URI like this:
    
    /web/interface/device/td-1

As mentioned above this endpoint take only POST requests with 2 parameters:
- **action** (mandatory) - this one of these GET/SET/CALL which is a method used to send a message to the device
- **data** (optional) - data send when doing the SET or CALL action if needed by the driver

The response for the service returns:
- **success** - true or false if the call has been executed without errors
- **data** - any data returned by the device
- **message** - in case of error this provides some more information

