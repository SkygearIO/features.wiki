# Devices

Each IoT device must provide a `platform` interface object to the SDK:
```
{
  config: {
    skygear: {
      endPoint: '',
      apiKey: '',
      iotDeviceSecret: '', // used for verifying that this is a device
    },
  },
  action: { // platform specific action, all optional.
    shutdown: async function() {}
    restart: async function() {}
  },
  // return a string that is unique to the hardware
  // could be SoC model + serial number
  getDeviceString: async function() {}
  getDeviceStatus: async function() {}
}
```
The `getDeviceStatus` function should return an object:
```
{
  sdkVersion: '',
  appVersion: '',
  ip: '' // or null
}
```

Each device has:

* a `deviceString` provided by the hardware
* a `deviceID` after registration
* a `loginID` after logging in (like a session ID)

# SDK Configuration

The environment variable `IOT_DEVICE_SECRET` is used to proof that a request comes from a device, this is used to set the device user's role to `iot-device` after registration.

# SDK API

`const skygearIoT = require('skygear-iot');`

## Properties
* `skygearIoT.platform`
* `skygearIoT.deviceID` (`iot_device._id` or null)
* `skygearIoT.loginID` (`iot_device_login._id` or null)

## Methods

* `skygearIoT.initialize(platform)` initializes SDK with a provided platform.
* `skygearIoT.log(message, attachment)` log to skygear portal (with optional object attachment)
* `skygearIoT.reportStatus()` report status to the skygear server
* `skygearIoT.getDeviceChannelName()` returns pubsub channel for this device

# Users and Roles

Each device has a skygear user:
* username: `deviceString`
* password: `deviceString`

There are 2 Skygera IoT specific roles:
* `iot-device` can write to the `iot_*` tables.
* `iot-manager` can read/write `iot_*` tables and send messages to devices using a lambda.

# Database Schema

* `iot_device`  (ACL: public no access)
    * _id (skygear user id)
    * class (string)
    * active (bool, true unless the device has been de-registered)

* `iot_device_login` (ACL: public no access)
    * device_id (FK: `iot_device._id`)
    * sdk_version (string)
    * app_version (string)

* `iot_device_status` (ACL: public no access)
    * device_id (FK: `iot_device._id`)
    * login_id (FK: `iot_device_login._id`)
    * status (online, offline)
    * ip (string)

## Determining Device Status

A device is online iff the latest `iot_device_status` record is created within X minutes of the current time AND the `status` field is `online`.

# PubSub

* `iot-<SHA256(deviceString)>`
    a secure channel for the server to send messages to a device, payload must be an object with atleast 1 key: "action". Some pre-defined actions are:
    * `iot-request-status`
    * `iot-shutdown`
    * `iot-restart`
```
{
  action: "",
  ...
}
```

# Lambda

* `iot:device-publish` (requires either master key OR `iot-manager` role)
    publish messages to device's secure channels

* `iot:log` (for device)
    logs message to the skygear portal

# JS SDK Changes

* Add handler/callback for access token renewal (AccessTokenNotAccepted)
* Add pubsub subscribe once helper function