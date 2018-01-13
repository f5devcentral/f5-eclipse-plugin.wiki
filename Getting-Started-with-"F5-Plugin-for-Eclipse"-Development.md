
# Getting Started with "F5 Plugin for Eclipse" Development

## Get the f5-eclipse code
You'll need to create a local git repository 
1. `mkdir *repo_name*`
2. `cd *repo_name*`
3. `git init`
4. `git clone https://github.com/f5devcentral/f5-eclipse-plugin.git`

If successful, you should now have a directory named *f5-eclipse* which contains all of the source for the F5 Eclipse feature and plugins.

## Eclipse Environment
Although development could be done outside of Eclipse, most Eclipse plugins are developed within the Eclipse IDE.  So download and install Eclipse if you haven't already:   http://www.eclipse.org/downloads/
There are multiple Eclipse flavors or "Packages".  Plugin development is usually done using the "Eclipse IDE for Java EE Developers".

## Create a new Plugin Project
Once you have Eclipse running, you can import the F5 Plugin source into a new project.
1. **File > Import...**
2. Expand the **General** folder, then choose **Existing Projects into Workspace**, then click **Next >**
3. Specify your root directory by clicking **Browse...** then browse on over to the f5-eclipse directory you got from git
4. Under **Projects** you should see one Feature and a few Plugins.  Make sure they are all checked, then click **Finish**

If successful, you should now see a the Feature and Plugins in the **Package Explorer**

To build and run, select any one of the plugins, then **Run > Run** or **Run > Debug**

A new instance of Eclipse will be spawned which will be running the F5 Eclipse plugin.  See the README for the project for how to use it.

## Export the Eclipse Plugin (Feature)
Once you've made your awesome improvements, and want to share it with others or just package it for your own use, you can do so using the Export feature.
1. **File > Export...**
2. Expand the **Plug-in Development** folder
3. Select **Deployable features**, click **Next >**
4. In the **Available Features** box, select **com.f5.irule.feature**
5. Specify a Destination.  You can either choose to create a Directory, an Archive (zip file) or to install to an existing Eclipse P2 Repository.  Once you specified that, click **Finish.**

Now, from any Eclipse instance, you can install the F5 Plugin by pointing to that directory, archive or repository: **Help > Install New Software...** 

# Package Overview
The F5 Eclipse solution is delivered as a &quot;Feature&quot;.
The Feature is comprised of 3 eclipse &quot;plugins&quot;:
- f5.irule.model
- f5.irule.core
- f5.irule.ui

The Feature also depends on third party packages:
- Eclipse (core and ui)
- Gson (JSON processing)
- DLTK (Editing features like Syntax Highlighting, Code Completion, etc.)

## High Level Package Dependencies
 ![Package Dependencies](images/dependencies.png)
 
## F5 Packages/Plugins
### com.f5.irule.ui
This Plugin implements the UI elements used by the Eclipse Feature to interact with the user, including the iRule Perspective, the Explorer View, Wizards, Actions, etc.
#### Important Classes:
##### IruleView
An org.eclipse.ui.views extension point that presents the left side navigation view, referred as the &#39;Explorer View&#39;.
The view let the user add a Big-IP and modify its resources.

It displays all Big-Ip [models](#modelobject-hierarchy) (iRules, Data-Groups, ILX, iAppsLX) as a tree, where each model is represented by an object in the com.f5.irule.model plugin.
 ![Package Dependencies](images/explorer.png)

##### ExplorerContentProvider
Content Provider for the **IruleView**.
Responsible for populating the model tree and listen for changes on the tree elements.

### com.f5.rest
This package provides an API to communicate with Big-IP systems over the F5 &quot;Rest Framework&quot;.
The com.f5.irule.model plugin uses its methods to do read/write operations on the Big-IP resources.

### com.f5.irule.model
This Plugin defines the data model classes (Connection, Rule, ModelFile, etc.) and the methods to do CRUD operations on model resources in Big-IP systems, using the F5 Rest Framework.
More info in [Model Architecture](#model-architecture)
#### Important Classes:
##### RuleProvider
A Controller between the model and the UI view, providing methods to parse content that was received from the Big-IP and transform it into [model](#modelobject-hierarchy) objects that can be presented in the Explorer View.
##### RestFramework
A bridge to the [com.f5.rest](#com.f5.rest) package.
The [models](#modelobject-hierarchy) in the com.f5.irule.model plugin use it to get their content from the Big-IP and to write content to the Big-IP.

### com.f5.irule.core, DLTK Editor Features
- Editor functionality for iRule based models, define the iRule variant of Tcl.
- Provide editing features
  - Syntax Highlighting,
  - Code Completion
  - Brace Matching
  - Code Completion
  - Hover Documentation

To support those editor features, the F5 Eclipse plugin uses Eclipse DLTK (Dynamic Languages ToolKit)
The DLTK plugins has most of this functionality for Tcl and Javascript resources.
It also provides an infrastructure for extending its Language/Syntax.
(There are currently two open sourced variants of Tcl supported by DLTK: XOTcl and incrTcl. Those are implemented by 69 and 59 Java classes/files, respectively.)
#### DLTK Extending classes
##### TclIruleCommandDetector
Implements **ITclCommandDetector** , **ITclCommandDetectorExtension**.
The  **detectCommand** () method is called in real-time as the user types to detect when a full command is recognized.
It works in tandem with an  **AbstractTclCommandProcessor**  and is leveraged by  **ScriptDocumentationProvider**  for displaying Hover Documentation.
This extension must be registered (in plugin.xml) as an extension to the org.eclipse.dltk.tcl.core.tclCommandDetector extension point.

##### TclIruleWhenCommandProcessor
Extends  **AbstractTclCommandProcessor**.
Processor for the iRule &#39;when&#39; command. It decides how to parse/process a command detected by an [ITclCommandDetector](#tclirulecommanddetector).

Note:
Each construct unique to iRules syntax (eg. when &lt;event&gt;) will probably need its processor implementation.
The implementation must be registered (in plugin.xml) as an extension to the org.eclipse.dltk.tcl.core.tclCommandProcessor extension point.

##### TclIruleKeywords
Implements  **ITclKeywords.**
Used to provide a list of keywords, composed of JET specified iRule Commands and Events.
The list is extracted from **irule-schema.json** via  **TclIruleSchema**.
This extension must be registered (in plugin.xml) as an extension to the org.eclipse.dltk.tcl.core.tclkeywords extension point.

##### TclIruleSchema
Utility class for reading **irule-schema.json** and creating lists of commands and events with a map to their descriptions.
It currently reads the **irule-schema.json** file from the local file system but eventually it should be able to get the file from the connected Big-IP. That has the added complexity that each connected Big-IP could have a unique schema and thus multiple iRule editors loaded with different schema.  Not sure if DLTK was meant to operate in that manner.

##### TclIruleScriptDocumentationProvider
Implements **IScriptDocumentationProvider**.
**getInfo()** implementation callbacks are used to provide documentation info during Code Completion and Hover Documentation triggers. This implementation uses the **TclIruleSchema**.getDescription() lookup
This extension must be registered (in plugin.xml) as an extension to org.eclipse.dltk.ui.scriptDocumentationProviders extension point.

Note:
The getInfo(String content) callback is called when the content is a standalone token, like a keyword.
The getInfo(IMember element, boolean lookIntoParents, boolean lookIntoExternal) callback appears to be called when the current token is not a known keyword but takes its semantical meaning from its context, like &#39;foo&#39; in the following examples:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;set foo bar;  set bar $foo;  proc foo {} {}.

# Model Architecture
The Eclipse Plug-In lets the User do _CRUD_ (Create, Read, Update, Delete) operations on remote Big-Ip models.
The models are resources on the Big-Ip of the following types:
- Ltm/Gtm iRules
- Ltm/Gtm Data-Groups
- ILX files (tcl and non-tcl)
- IAppsLX files (js, json, htm...)

When the eclipse plugin loads a Big-Ip connection, it makes REST requests to get lists of all model items from the Big-IP and use them to construct the Explorer View.
(See [General Flow of Adding/Loading a Connection](#adding/loading-a-connection))

## ModelObject
All model items are represented by Objects which all inherit from the
_com.f5.irule.model.ModelObject_ abstract class.

Each model type is represented by its own extending class of the ModelObject class.
Each item in the Explorer View (directories and files) is represented by a ModelObject instance.
The ModelObject has also non-file descendants that facilitate in building the Explorer View.
(Such as Connection, Folders...)

### CRUD REST Methods
The ModelObject class presents these methods for sending REST requests to the Big-IP
In order to do any of the CRUD operations on the different resources:

iControlRestPost(RequestCompletion completion);
iControlRestGet(RequestCompletion completion);
iControlRestPatch(RequestCompletion completion);
iControlRestDelete(RequestCompletion completion);

Each of the ModelObject descendants has its own implementation (different REST request structure and logic) to the CRUD REST methods.

RequestCompletion is the Callback interface for processing the response to a REST request that had been sent to the Big-IP. Usually the completion includes local file system update and UI modifications to inform the user about the response.

## ModelObject Hierarchy
    ModelObject
        ModelFile -         File resource model (not ltm/gtm iRule)
            DataGroup -             Data-Group model
            IAppsLxModelFile -      IAppsLX resource file
            ILXModelFile -          ILX resource file (non-tcl)
                ILXRuleModelFile -  Tcl ILX resources
        ModelParent -               Directory/Container of sub models
            Connection
                BigIpConnection -   Big-Ip Connection project
            DataGroupsModelParent - Folder of Data-Groups
            ModelRoot -             Root of Explorer View
            WorkspaceModelParent -  ILX workspace directory
        Rule
            RestRule -              Ltm/Gtm Tcl iRule

# Threads and Jobs:
## Thread - main
The user-interface thread, responsible for all UI interactions with the user.
When the user does an operation (like double clicking a Model item), this thread does the logic to process the user operation and trigger an event that involves REST communication with the Big-IP.
When a response is received from the Big-IP, this thread and only this thread is allowed to do UI modifications to show the data to the user.

A common way to schedule a UI modification event is by calling the
**org.eclipse.swt.widgets.Display.asyncExec(Runnable runnable)** method.
The Runnable wraps the code that does the actual UI change.

For example - com. f5. irule. ui. views. ExplorerContentProvider.syncWithUi()

![ExplorerContentProvider.syncWithUi()](https://f5-my.sharepoint.com/personal/y_yatuv_f5_com/_layouts/15/guestaccess.aspx?guestaccesstoken=UCaXHIYpvMhM5n0VX%2bduCOcgQEyiufaiN5rXZbU%2fe%2bo%3d&docid=2_174c62813dbcd4ecfa9ce4c0c5027bd25&rev=1)


## ConnectionJob, Worker-\* Thread
An eclipse **org.eclipse.core.runtime.jobs.Job** â€“ its runnable is scheduled by the job manager.
Triggered by a user UI operation, the main thread schedules a Job in order to do REST communication with the Big-IP and get data to display to the user.
The ConnectionJob also updates the connection job counter in order to keep track on the number of executed jobs per Connection at any given time.

## RequestCompletion.completed(...), Non-Blocking treadPool Thread
Any REST request that is sent to the Big-IP is coupled with a **com.f5.irule.model.RequestCompletion** callback object.
When a response arrives in regular (non-proxy) mode, a â€˜Non-Blocking thread poolâ€™ thread executes the **RequestCompletion.completed(String method, String uri, JsonObject responseBody)** logic in case of successful response or the **RequestCompletion.failed(Exception ex, String method, String uri, String responseBody)** logic in case of failure response.

# Basic Flows

## Adding/Loading a Connection
( And building the UI Table )
1. User presses the &#39;Add Connection&#39; Button, fills the connection details and presses Finish.
2. The &#39;main&#39; thread handles the &#39;Add Connection&#39; event and schedules a job to open a connection to the Big-IP
3. A ConnectionJob thread checks connectivity to the Big-IP and initiates communication by sending a &#39;Get Version&#39; REST request
4. Non-Blocking thread processes the response and schedules next request job: &#39;Get Provision&#39; REST request
5. Non-Blocking thread processes the response and schedules next request job: &#39;Get Partitions&#39; REST request
6. For each model type:
a. A &#39;List Model items&#39; REST request is sent to the Big-IP
b. When the response is received, it processes the json response, parse its model items and present them in the UI table
 ![Add Connection, Build UI Table](images/add-connection.png)

## List Irules example
### List Model Items
    PartitionsCompletion.completed(...)
        ExplorerContentProvider.loadResources(BigIPConnection)
            ExplorerContentProvider.loadModuleJobs(...)
                RestFramework.sendRequestJob(...)
    
    GET https://<bigip-IP-address>/mgmt/tm/ltm/rule/?$select=name,apiAnonymous,partition,fullPath
    Completion: LoadIrulesCompletion

### Process Response
**Json response:**
{
&nbsp;&nbsp;kind: &quot;tm:ltm:rule:rulecollectionstate&quot;,
&nbsp;&nbsp;selfLink: &quot; [https://localhost/mgmt/tm/ltm/rule?$select=name%2CapiAnonymous%2Cpartition%2CfullPath&amp;ver=13.1.0](https://localhost/mgmt/tm/ltm/rule?%24select=name%2CapiAnonymous%2Cpartition%2CfullPath&amp;ver=13.1.0)&quot;,
&nbsp;&nbsp;items: [
&nbsp;&nbsp;&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;name: &quot;R2&quot;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;partition: &quot;Common&quot;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;fullPath: &quot;/Common/R2&quot;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;apiAnonymous: &quot;# test 2 when RULE\_INIT { puts &quot;v2a&quot; }&quot;
&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;name: &quot;TestRule1&quot;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;partition: &quot;Common&quot;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;fullPath: &quot;/Common/TestRule1&quot;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;apiAnonymous: &quot;# test 8 when RULE\_INIT { puts &quot;v2a&quot; }&quot;
&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;{},
&nbsp;&nbsp;&nbsp;&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;{}
&nbsp;&nbsp;]
}

    LoadIrulesCompletion.completed(...)
        RuleProvider.parseIrules(...) ,
        For each json item (name, partition, fullPath, apiAnonymous)
            RuleProvider.createRule(...)
                new RestRule(ruleName, conn, partition, type, path)

### Present the model items in the UI table:
    LoadIrulesCompletion.completed(...)
        ExplorerContentProvider.fillExplorerIrules(...)
        For each iRule model:
            ExplorerContentProvider.addParsedModel(...)
            ModelParent.addChild(...)
        ExplorerContentProvider.syncWithUi()

## Get Model Content Flow
And open an Eclipse editor with the model content
1. User selects a model item from UI table and opens it
(By double-click or right-click -&gt; open)
2. The &#39;main&#39; thread handles the &#39;Open Model&#39; event
and schedules a job to get the Model content from the Big-IP.
3. A ConnectionJob thread runs the Model [iControlRestGet(RequestCompletion completion)](#crud-rest-methods) method in order to send a &#39;Get Content&#39; REST request to the Big-Ip and process its response.
4. Non-Blocking thread parses the response and schedules a job for the response process
5. A ConnectionJob thread processes the response:
  a. Sets the model content in the eclipse project local file system
  b. Schedules the &#39;main&#39; UI thread to open the relevant model resource editor.
6. The &#39;main&#39; thread opens the relevant editor from the saved model local resource file

 ![Package Dependencies](images/get-model-content.png)

### Open Irule example:
#### Open iRule (UI &#39;main&#39; thread):
User double clicks on an iRule Model (Type â€“ RestRule)

    IruleView$DoubleClickListener.doubleClick(DoubleClickEvent)
        RestGetOpenFileEditorAction.getElementResource(ModelObject)
            IruleView.restGetOpenFileEditor(ModelObject, IWorkbenchPage)
                (RestRule) ModelObject.iControlRestGetJob(RequestCompletion completion, ISchedulingRule mutex)

#### Create and Send GET iRule content REST reqeust

    RestRule.iControlRestGet(RequestCompletion)
        RestFramework.sendRequest(...)
            RestFramework.sendRequestToBigIP(...)
                 RestFramework.restSendRequest(...)
    
    GET https://<bigip-IP-address>/mgmt/tm/ltm/rule/~Common~R1/?$select=name,apiAnonymous
    Completion: ProcessResponseJobCompletion

#### Process Response:
**Json response :**
{
&nbsp;&nbsp;name: &quot;R1&quot;,
&nbsp;&nbsp;apiAnonymous: &quot;# test 1 Postman\r\nwhen RULE\_INIT { puts \&quot;v2a\&quot; }&quot;
}

##### Parse the model content from the response
    RestRequestCompletionBridge.completed(RestOperation)
        RestRequestCompletionBridge.doCompleted(...)
            RuleProvider.parseElement(String)

##### Set the model content in the eclipse project local file system
    RestRule(ModelObject).doProcessResponse(String, JsonObject)
        RestRule(ModelObject).setResponseLocally(JsonObject)
            RestRule.setResponseContents(IFile, String)
                RestRule.setFileContent(IFile)

##### Schedule the &#39;main&#39; UI thread to open the relevant model resource editor
    ModelObject$ProcessResponseJob.run(IProgressMonitor)
        ProcessResponseJobCompletion$1.run()
            Util.syncWithUi()
                ExplorerContentProvider.syncWithUi()

## Add a New Model Flow
1. User adds a new model in a chosen folder
(Right Click on a Folder Model -&gt; New ...)
2. The &#39;main&#39; thread handles the &#39;Create model&#39; event
and schedules a job to post the Model to the Big-IP.
3. A ConnectionJob thread runs the Model [iControlRestPost(RequestCompletion completion)](#crud-rest-methods) method in order to send a &#39;Post Model&#39; REST request
4. Non-Blocking thread parses the response and schedules a job for the response process
5. A ConnectionJob thread processes the response:
 a. Creates a new file in the project local file system with the content from the response.
 b. Schedules the &#39;main&#39; UI thread to open the relevant model resource editor.
6. The &#39;main&#39; thread opens the relevant editor from the saved model local resource file

 ![Package Dependencies](images/add-new-model-flow.png)

## Modify Model Content Flow
1. User modifies the content of a model resource in the model UI editor
and then saves the file (ctrl s)
2. The &#39;main&#39; thread handles the &#39;Resource Changed&#39; event.
and schedules a job to patch the Model content to the Big-IP.
3. A ConnectionJob thread runs the Model [iControlRestPatch(RequestCompletion completion)](#crud-rest-methods) method in order to send a &#39;Patch Content&#39; REST request
4. Non-Blocking thread parses the response and schedules a job for the response process
5. A ConnectionJob thread processes the response:
 a. Sets the model content in the eclipse project local file system
(Although original content is taken from the local file, when the response arrives it overrides the file content with the content in the response to make sure the local file is in sync with the Big-IP)
 b. Schedules the &#39;main&#39; UI thread to open the relevant model resource editor.
(If the editor is not already open)
6. The &#39;main&#39; thread opens the relevant editor from the saved model local resource file

 ![Package Dependencies](images/modify-model-content-flow.png)

## Delete Model Flow
1. User start Delete Wizard (Right Click on a Model -&gt; Delete)
2. Delete Wizard is running and user is asked to confirm deletion.
3. If the user presses the Confirm button, the &#39;main&#39; thread handles the &#39;Delete&#39; event
and schedules a job to delete the Model from the Big-IP.
4. A ConnectionJob thread runs the Model [iControlRestDelete(RequestCompletion completion)](#crud-rest-methods) method in order to send a &#39;Delete Model&#39; REST request
5. Non-Blocking thread parses the response and schedules a Delete Job.
6. A Delete Job thread deletes the model resource from the local file system.

 ![Package Dependencies](images/delete-model-flow.png)

# Offline Mode
The eclipse plugin has the option to work in Offline Mode.
This mode lets the user do model resource modifications without synching them to the Big-Ip,
But instead save them only on the local file system.

The plug-in keeps track on all Offline changed resources.
The user then can switch back to Online mode, connect to the Big-Ip
And synchronize all the changes to the Big-Ip at once.

## Pertinent Code
### Model
#### BigIpConnection
- boolean onlineMode - Flag indicating the mode of the connection
Saved also as project persistent property in order to keep connection mode between eclipse sessions.

#### ModelObject
- boolean locallyModified
- boolean locallyAdded
Indicate if a certain model was added or modified only in the plugin local file system
(Un-synched with the Big-IP)

### UI

#### IruleView.fillContextMenu(IMenuManager manager)
CONNECTION case - Add com.f5.irule.ui.actions.SwitchModeAction :
Offline/Online toggle option to a Big-IP object context menu

#### SwitchModeAction
Toggles the Offline/Online mode of the BigIPConnection model

#### SwitchConnectionOfflineCompletion
A RequestCompletion that get the Connection models contents from the Big-IP by calling
the ModelObject.iControlRestGet() method of each models and set them in the local file system.

#### SwitchConnectionOnlineCompletion
A RequestCompletion that opens the SyncModifiedResourcesWizard in order to let the user
Synchronize any modified resources to the Big-IP by calling
The ModelObject.iControlRestPatch() method of each of the modified models.

#### SyncModifiedResourcesWizard, SyncModifiedResourcesPage
A Wizard that displays a check-box list of all locally edited resources (new or modified).
The user can then select the resources that have to be synched to the Big-IP.
For each of the selected resources it schedules a job to update the Big-IP about the model changed content.

### Persisting flags between eclipse sessions (restarts)
In order to keep the locally modified flags between eclipse sessions, the following technique is used:
1. The plugin keeps in the project persistent properties the time stamp of responses for each of the models it had previously got their content from the Big-Ip using the REST api.
Code: **ModelObject.doProcessResponse(String uri, JsonObject jsonBody)**
- Update this model resource modification stamp in the project persistent properties.
- Set the locallyModified and the locallyAdded flags to false. 

2. When a model object is constructed the plugin determine the locallyModified flag of the model by comparing its file resource time stamp with the response time stamp that is saved in the project persistent property.
(Same time stamps -&gt; Not locally modified)
Code:**ModelObject.setLocallyFlags()**

## Switching Modes
### Switching to Offline Mode
When switching to Offline Mode the plugin would try to get all the models resources from the Big-Ip and set them in the local file system, so the user would be able to work on all of the models in offline.

Flow:
1. The user right clicks a Connection item in the UI table and selects &#39;Offline&#39;
2. A Connectivity check is done to make sure Big-Ip is reachable.
3. The plugin checks which models were not changed locally
For each of those models it schedules a GET job to get the model content from the Big-Ip.
4. Any received response is parsed and its content is saved in the local file system.

 ![Package Dependencies](images/switch-mode-offline.png)

### Switching to Online Mode
When switching to Online Mode the plugin would let the user select changed resource. Then it would try to update the Big-Ip about each of the selected changed model resources, by calling the model [Patch/Post](#crud-rest-methods) method .

Flow:
1. While in Offline mode, The user right clicks a Connection item in the UI table and selects &#39;Online&#39;
2. A Connectivity check is done to make sure Big-Ip is reachable.
3. The SwitchModeAction runs the SyncModifiedResourcesWizard to let the user select which models to sync with the Big-Ip.
4. The User selects which models to sync and presses Finish.
5. For each of the selected modified models,
The plugin schedules an update job (Post or Patch) to synchronize the model content to Big-Ip.
The plugin would try to update the Big-Ip, by calling the model [Patch/Post](#crud-rest-methods) method .
6. After synching all selected models, the plugin notifies the user about the synchronization finish.

 ![Package Dependencies](images/switch-mode-online.png)

## In Offline Mode
When the use opens a model item from the UI table, the plug-in opens the editor for the model from the local file resource.
The user can also create new model files. The plugin will POST all of them to the Big-IP when the user would switch back to Online Mode.

### UI Pertinent Code
1.	**IruleView.restGetOpenFileEditor(ModelObjectModelObject obj, IWorkbenchPageIWorkbenchPage page)**
In Offline mode, open the file from the local file system
2.	**DeltaModelFileVisitorDeltaModelFileVisitor.ignoreModel(ModelObjectModelObject model)**
When saving a model resource in Offline mode, do not update the Big-Ip.

## In Online Mode
The user can save a model resource only to the local file system also in Online mode.
When right-clicking a model item, the user would have the option to save locally without updating the Big-Ip.
In that case the model would be flagged as locallyModified (not synched with the Big-Ip).

Once a model locallyModified flag is set to true, it will remain that way through save operations,
And each time the user would save the model editor, it will only save it to the local file without synching to the Big-IP.

The user can sync the changed model to the Big-IP at any time.
If the synching completes successfully then the locallyModified flag is set to false.

In General, there are 4 context actions that the user can do on a dirty locally modified resource:
1. Save to Big-Ip
2. Save to local file.
3. Reload (Discard local changes)
4. Delete (both locally and on Big-Ip)

### UI Pertinent Code

1. **IruleView.addFileActions(...)**
Add context actions based on connection online Mode, the model locallyModified flag and the editor state (closed, open or dirty).
2. **OpenLocalFileAction** - Action that opens the model IDE from the local file.
3. **SyncToBigIPAction** - Action that updates the Big-IP with the model content.
4. **SaveFileAction** - Action that saves the editor content to the model file.
5. **RestGetOpenFileEditorAction** - Action that gets the file content from the Big-IP,
Sets it in the local file and open the IDE editor.

# Proxy Connection
The eclipse plugin has the option to connect to the Big-IP through a proxy server.
When working in proxy mode, the plug-in opens an http tunnel to the Big-IP through the proxy server in order to perform each of the [CRUD operations](#crud-rest-methods).

 ![Request through Proxy](images/proxy-connection.png)

## Pertinent Code
### Model

#### RestFramework
- sendRequestToBigIP(...)
If the BigIPConnection uses proxy, then use the ProxyUtil.sendRequest() to send the request.
Otherwise use the f5.rest.jar RestRequestSender to send a REST request to the Big-IP.
- syncUploadResource(...)
Synchronously upload the resource to the Big-IP.
If the BigIPConnection uses proxy, then use the ProxyUtil.uploadResource() to upload the file.
Otherwise use the f5.rest.jar RestFileSender file-transfer/uploads REST api to upload the file.

#### ProxyUtil
A utility class for working with proxy server.
This class uses the org.apache.http library to open an SSL https tunnel to the remote Big-IP through a proxy server,
execute REST requests to the remote Big-IP using the tunnel and process the response from the Big-IP.

- sendRequest(...)
Create an HttpRequest corresponding to the RestMethod argument.
Set the request RequestConfig Proxy with the proxy address.
Create a Proxy HttpClient, use it to open an SSL https tunnel
and execute the request to the remote host.
Read the response body of the received HttpResponse and
execute the RequestCompletion.completed(String, String, JsonObject) method.
In case of an error call the RequestCompletion.failed(Exception, String, String, String) method instead.
Close the proxy client when finish 
- uploadResource(...)
Upload a local file to the Big-IP
1. Create a POST HttpRequest with 1024 * 1024 content-range.
2. Create a Proxy HttpClient to be used to open an SSL https tunnel to remote server.
3. Use the ProxyRestFileSender to upload the local file to the Big-ip.

#### ProxyRestFileSender
Helper that uploads files to the Big-ip with raw data from the local file system.

#### RestRequestCompletionBridge
A Bridge between com.f5.rest.common.RestRequestCompletion and RequestCompletion.
The Bridge delegates processing the RestRequestSender.sendRequest(RestOperation) response
to the RequestCompletion interface used by the plug-in.

#### Connection
- proxyDetails â€“ Proxy metadata (ip, port, user, password, useProxy flag)

#### BigIPConnection
- getURI(String endpoint) / getURI(String module, String component)
If the connection does not use proxy than return a RestURI
containing the connection address and the endpoint arguments.
If the connection use proxy than return a RestURI without the connection address
since the big-ip address is already known to the proxy.
	 
### UI
#### NewConnectionPage
- ProxySettingsBlock - used to add a proxy details Control to the new Connection Wizard.

#### ConnectionPropertiesPage
- ProxySettingsBlock - used to add a proxy details Control to the properties page.

#### ProxySettingsBlock
- Container of Proxy details.  Capable of adding swt control to a UI page/wizard

