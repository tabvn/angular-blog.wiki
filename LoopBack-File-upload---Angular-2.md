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

## Angular 2

* Sample of image-uload component
```javascript

import {Component, OnInit, Input, Output, EventEmitter, OnChanges, ViewChild} from '@angular/core';
import {FileService} from "../../file.service";
import {FileObject} from "../../file";
import {Subject} from "rxjs";

@Component({
  selector: 'image-upload',
  templateUrl: './image-upload.component.html',
  styleUrls: ['./image-upload.component.css'],
  providers: [FileService]
})
export class ImageUploadComponent implements OnInit, OnChanges {


  @Input() elementId: string = "";
  @Input() value: FileObject[];
  @Input() multiple: boolean;
  @Input() label: string;
  @Input() description: string;
  @Input() limit: number = 1;
  @Output() onUpload = new EventEmitter<FileObject>();
  @Output() onDelete = new EventEmitter<FileObject>();
  @ViewChild("fileInput") fileInput;


  constructor(private fileService: FileService) {

  }


  files: FileObject[] = [];

  images = [];
  errorMessage: string = null;
  didSetValue: boolean = false;

  ngOnInit() {

  }


  ngOnChanges() {

    if (this.value && this.value.length && this.value[0] && !this.didSetValue) {

      this.files = this.value;
      this.didSetValue = true;
    }
  }

  onDeleteFile(index) {

    let file = this.files[index];
    if (file) {

      this.fileService.delete(file.id).subscribe(res => {
        this.files.splice(index, 1);
        this.onDelete.emit(file);
      }, err => {
        let errObj = err.json();
        if (typeof errObj !== "undefined" && errObj.error) {
          this.errorMessage = errObj.error.message;
        } else {
          this.errorMessage = "An error";
        }

      })

    }

  }

  uploading: boolean = false;


  onFileChange(input) {

    this.uploading = true;
    let fi = this.fileInput.nativeElement;

    if (fi.files && fi.files[0]) {

      for (let fileToUpload of fi.files) {


        let validation = this.fileService.validateFile(fileToUpload);
        if (!validation) {
          this.errorMessage = "File type is not valid or too large.";
          input.value = null;
          this.fileInput.nativeElement.value = null;
          this.uploading = false;

        } else {

          this.fileService.upload(fileToUpload).subscribe(file => {

            this.uploading = false;

            this.files.push(file);
            this.onUpload.emit(file);
            input.value = null;
            this.fileInput.nativeElement.value = null;

          }, err => {
            console.log(err);
            this.uploading = false;
            this.errorMessage = "Unable upload file.";
            input.value = null;
            this.fileInput.nativeElement.value = null;
          });
        }


      }


    }


  }


}


```

* Template of the component
```html

<div class="form-group image-upload-wrapper">
  <label>{{label}}</label>
  <span class="uploading" *ngIf="uploading"></span>
  <div *ngIf="files.length < limit">
    <input [hidden]="files.length > limit" #fileInput (change)="onFileChange(fileInput)" type="file" id="{{elementId}}"
           [multiple]="false" accept="image/*">
    <p class="help-block">{{description}}.</p>
  </div>

  <p *ngIf="errorMessage" class="alert alert-danger">{{ errorMessage }}</p>
  <ul *ngIf="files.length" class="uploaded-images">
    <li *ngFor="let file of files; let i = index">
      <img width="50" height="50" src='{{ fileService.getFileUrl(file.name) }}' alt=""/>
      <span title="Delete" (click)="onDeleteFile(i)" class="delete"><i class="fa fa-trash"></i></span>
    </li>
  </ul>


</div>

```

* File services

```javascript
import {Injectable} from '@angular/core';
import {Headers, Http, Response} from '@angular/http';

import 'rxjs/add/operator/toPromise'
import 'rxjs/add/operator/catch';
import 'rxjs/add/operator/map';
import {Observable}     from 'rxjs/Observable';
import {Tabvn} from "./tabvn";
import {FileObject} from "./file";
import {unescape} from "querystring";
import {User} from "./user/user";


@Injectable()
export class FileService {
  private headers = new Headers({
    // 'Content-Type': 'application/json',
    'Authorization': Tabvn.auth().getCurrentUserSession(),
  });

  private fileUrl = Tabvn.config().get('serverUrl') + '/files';


  constructor(private http: Http) {

    this.updateHeaders();
  }

  updateHeaders() {

    let currentUser: any = Tabvn.auth().currentUser();

    if (!currentUser) {
      this.headers.delete("Authorization");
    } else {

      let sessionToken: any = Tabvn.auth().getCurrentUserSession();
      this.headers.set("Authorization", sessionToken);
    }
  }

  delete(id): Observable<any> {


    this.updateHeaders();
    this.headers.set("Content-Type", "application/json");

    let url = this.fileUrl + '/' + id;
    return this.http.delete(url, {headers: this.headers}).map(res => res).catch(err=>{
      return Observable.throw(err);
    })

  }

  upload(file): Observable<FileObject> {


    this.updateHeaders();

    let data = new FormData();
    data.append("file", file);

    return this.http.post(this.fileUrl + '/upload', data, {headers: this.headers}).map(res=> res.json()).catch(err => {
      return Observable.throw(err);
    });


  }


  private handleError(error: any): Promise<any> {
    return Promise.reject(error.message || error);
  }


  dataURItoBlob(dataURI) {
    // convert base64/URLEncoded data component to raw binary data held in a string
    var byteString;
    if (dataURI.split(',')[0].indexOf('base64') >= 0)
      byteString = atob(dataURI.split(',')[1]);
    else

      byteString = unescape(dataURI.split(',')[1]);

    // separate out the mime component
    var mimeString = dataURI.split(',')[0].split(':')[1].split(';')[0];

    // write the bytes of the string to a typed array
    var ia = new Uint8Array(byteString.length);
    for (var i = 0; i < byteString.length; i++) {
      ia[i] = byteString.charCodeAt(i);
    }

    return new Blob([ia], {type: mimeString});
  }

  validateFile(file): boolean {

    let fileAcceptTypes: string[] = Tabvn.config().get('fileUploadAcceptTypes');
    let fileSizeMaximum: number = Tabvn.config().get('fileUploadMaximumSize');


    let fileType = file.type;
    let fileSize = file.size;


    for (let ftype of fileAcceptTypes) {


      if (ftype === fileType && fileSize <= fileSizeMaximum) {

        return true;
      }
    }

    return false;

  }

  getFileUrl(name): string {

    return Tabvn.config().get("fileServerUrl") + '/' + name;
  }


}

```


* Use file upload component in another component 

```html
<div class="form-group">
      <label id="post-images">Image</label>
      <image-upload [value]="images" [description]="'Image file only.'" [elementId]="'post-images'" [limit]="5"
                    [multiple]="false" (onUpload)="onImageUpload($event)"
                    (onDelete)="onImageDelete($event)"></image-upload>
    </div>
```