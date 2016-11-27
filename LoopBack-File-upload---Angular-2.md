# Loopback Upload file + Angular 2 
## Component need install: 

* loopback-component-storage: https://github.com/strongloop/loopback-component-storage
* Documents: https://apidocs.strongloop.com/loopback-component-storage/#loopback-storage-service
* Example: https://github.com/strongloop/loopback-example-storage

## Configurations:
* Server/middleware.json add : 


```javascript
"parse": {
    "body-parser#json": {
      "params": {
        "limit": "50mb"
      }
    },
    "body-parser#urlencoded": {
      "params": {
        "limit": "50mb",
        "extended": true
      }
    }
  },
```
   

* in server/model-config.json create new model , set public false 

```javascript
"container": {
    "dataSource": "storage",
    "public": false
  },`
* Create new folder under /server/storage/public
* Let create new file model storage all file information belong to file storage and user who uploaded that file. in model-config.json
`"file": {
    "dataSource": "db",
    "public": true
  },
```

* Create file providers.json if you are using amazone s3 storage file upload: 

```javascript
{
  "rackspace": {
    "username": "your-rackspace-username",
    "apiKey": "your-rackspace-api-key",
    "region": "DFW"
  },
  "amazon": {
    "key": "your-amazon-key",
    "keyId": "your-amazon-key-id"
  }
}
```

* create /server/models/container.js 

```javascript
module.exports = function(Container) {

};
```
* Create file /server/models/container.json 

```javascript
{
  "name": "container",
  "base": "Model",
  "properties": {},
  "validations": [],
  "relations": {},
  "acls": [
    {
      "accessType": "*",
      "principalType": "ROLE",
      "principalId": "$everyone",
      "permission": "DENY"
    },
    {
      "accessType": "*",
      "principalType": "ROLE",
      "principalId": "administrator",
      "permission": "ALLOW"
    }
  ],
  "methods": {}
}
```

* Create /common/model/file.js

```javascript

'use strict';

module.exports = function (File) {


  var app = require('../../server/server');

  var g = require('strong-globalize')();

  var publicContainer = "public";

  File.upload = function (ctx, options, cb) {
    if (!options) options = {
      maxFileSize: app.datasources.storage.connector.maxFileSize,
    };
    ctx.req.params.container = publicContainer;

    File.app.models.container.upload(ctx.req, ctx.result, options, function (err, fileObj) {

      if (err) {
        cb(err);
      } else {

        if (typeof fileObj.files.file == "undefined" || fileObj.files.file === null) {
          var err = new Error(g.f('Upload error. Param of file should have name is: file'));
          cb(err);
        } else {

          var fileInfo = fileObj.files.file[0];
          File.create({
            name: fileInfo.name,
            type: fileInfo.type,
            container: fileInfo.container,
            size: fileInfo.size,
            userId: ctx.req.accessToken.userId
          }, function (err, obj) {
            if (err !== null) {
              cb(err);
            } else {
              cb(null, obj);
            }
          });


        }

      }
    });
  };


  File.download = function (file, ctx, res, cb) {

    ctx.req.params.container = publicContainer;

    File.app.models.container.download(publicContainer, file, ctx.req, res, function (err, file) {

      if (err) {
        cb(err);
      } else {
        cb(null, file);
      }

    });


  };

  File.remoteMethod(
    'upload',
    {
      description: 'Uploads a file',
      accepts: [
        {arg: 'ctx', type: 'object', http: {source: 'context'}},
        {arg: 'options', type: 'object', http: {source: 'query'}}
      ],
      returns: {
        arg: 'fileObject', type: 'object', root: true
      },
      http: {verb: 'post'}
    }
  );


  File.remoteMethod(
    'download',
    {
      description: 'Download a file',
      accepts: [
        {arg: 'file', type: 'string', 'http': {source: 'path'}},
        {arg: 'ctx', type: 'object', http: {source: 'context'}},
        {arg: 'res', type: 'object', 'http': {source: 'res'}},
      ],
      returns: {
        arg: 'file', type: 'object', root: true
      },
      http: {path: '/download/:file', verb: 'get'}
    }
  );


  // hook before delete file object in model we also delete the file in container

  File.observe('before delete', function (ctx, next) {

    var fileId = ctx.where.id;

    File.findById(fileId, function (err, f) {
      if (f) {
        //console.log("deleting the file: ", f);

        File.app.models.container.removeFile(publicContainer, f.name, function (err) {
          if (err) {
            console.log(err);
          }

        });

      }


    });

    next();

  });


};
```

* Create /common/models/file.json
```javascript
{
  "name": "file",
  "base": "PersistedModel",
  "idInjection": true,
  "options": {
    "validateUpsert": true
  },
  "mixins": {
    "TimeStamp": true
  },
  "properties": {
    "name": {
      "type": "string"
    },
    "container": {
      "type": "string",
      "required": true,
      "default": "public"
    },
    "type": {
      "type": "string"
    },
    "size": {
      "type": "number"
    }
  },
  "validations": [],
  "relations": {
    "user": {
      "type": "belongsTo",
      "model": "user"
    }
  },
  "acls": [
    {
      "accessType": "*",
      "principalType": "ROLE",
      "principalId": "$everyone",
      "permission": "DENY"
    },
    {
      "accessType": "*",
      "principalType": "ROLE",
      "principalId": "administrator",
      "permission": "ALLOW"
    },
    {
      "accessType": "EXECUTE",
      "principalType": "ROLE",
      "principalId": "$authenticated",
      "permission": "ALLOW",
      "property": "upload"
    },
    {
      "accessType": "EXECUTE",
      "principalType": "ROLE",
      "principalId": "$everyone",
      "permission": "ALLOW",
      "property": "download"
    },
    {
      "accessType": "EXECUTE",
      "principalType": "ROLE",
      "principalId": "$ownner",
      "permission": "ALLOW",
      "property": "findById"
    },
    {
      "accessType": "EXECUTE",
      "principalType": "ROLE",
      "principalId": "$owner",
      "permission": "ALLOW",
      "property": "deleteById"
    },
    {
      "accessType": "EXECUTE",
      "principalType": "ROLE",
      "principalId": "$owner",
      "permission": "ALLOW",
      "property": "destroyById"
    }
  ],
  "methods": {}
}
```
