# **eViewer Merging & Creating New Document Sample**

The eViewer Merging and Creating New Document Sample is a client-side
web application that showcases document manipulation features, including
the ability to merge multiple documents and create new ones within the
browser.

-   The **Append** feature allows users to combine multiple documents
    into a single file, facilitating seamless document management.

-   The **Create New Document** functionality enables users to generate
    a new, blank document or add selected pages into a new file.

This sample operates entirely on the client side, eliminating the need
for server-side processing for document rendering or interaction.

## **Set up eViewer**

Follow the steps below to run the eViewer Merging & Creating New
Document Sample:

-   Clone this repository and host it via an HTTP server.

-   Download the viewer static files from the [eViewer7 npm
    repo](mailto:(https://www.npmjs.com/package/@mstechusa/eviewer7))
    into the **viewer** folder. All viewer files should be placed in the
    root viewer folder.

-   Open the **eViewerPage.html** file in your browser to launch the
    viewer.

## **Using Append and Create New Document in eViewer**

Once the eViewer is launched, you can use the following steps to try out
the Append and Create New Document Features.

### **Append (Merge) Documents**:

The Append feature allows you to combine multiple documents into a
single file directly within the eViewer interface. To use this feature,
follow these steps:

-   Open the primary document you want to use.

-   Select the page from which you want to append the additional
    document.

-   Click **Append Document** from the top toolbar.

-   Choose a file or drag and drop the secondary document you wish to
    append to the open file.

-   The newly merged document will appear in the viewer. You can
    continue to add more documents accordingly.

![](
https://eviewer.net/wp-content/uploads/2025/11/Append-Document.png)


### **Creating a New Document**:

The Create New Document feature enables users to generate a blank or
custom document directly in eViewer.

-   Click on the **New Document** option in the top toolbar.

-   A blank document will appear in the viewer.

-   Add selected pages from existing documents to build a new one.

![](
https://eviewer.net/wp-content/uploads/2025/11/New-Document.png)

## **Append & Create New Document via APIs**

In addition to using the toolbar options, users can also execute
**Append** and **Create New Document** operations through the **APIs
panel** located at the top of the eViewer interface (as shown in the
image below).

This feature enables developers and advanced users to interact with
eViewer programmatically for greater flexibility.

-   **Append Document** - This option triggers the [**Append Document
    API**](https://eviewer.net/developer-guide/#Append_Document),
    allowing you to merge another document into the currently loaded
    file. You can specify the source document and target position for
    precise control over where the content is added.

-   **Create New Document** - This function uses the [**Create New
    Document API**](https://eviewer.net/developer-guide/#New_Document)
    to generate a new file. You can create a blank document and assemble
    selected pages from one or more existing documents.

This API-driven approach provides a direct way to interact with these
operations without relying solely on the viewer's graphical interface.

![](https://eviewer.net/wp-content/uploads/2025/11/Merging-Creating-New-Document-API.png)


For detailed information on API methods, parameters, and integration
examples, please refer to the official developer documentation:
<https://eviewer.net/developer-guide/>

## **API Implementation Code**

This section contains the JavaScript functions used to perform
**Append** and **New Document** operations programmatically in the
eViewer application.

```javascript
function createNewDoc() {
  eViewerObj.documentService.newDocument("pdf");
}

function appendDocument() {
  let fileUrl;
  let file = null; // file object goes here
  let reader = new FileReader();
  reader.readAsDataURL(file);
  reader.onload = (event) => {
    fileUrl = reader.result;
  };
  setTimeout(() => {
    eViewerObj.documentService.appendDocument(file, fileUrl);
  }, 100);
}
```

## **Try the Demo**

Experience the live version of this sample here:

[Live
Demo](https://mst2019b2.eastus.cloudapp.azure.com:8443/eviewer7-create-new-Document)

## **License**

The license key is provided by **MST**.

For more information or licensing inquiries, please get in touch with us
at <info@ms-technology.com>
