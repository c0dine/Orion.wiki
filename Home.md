# Types

  - [OrionDelegate](https://github.com/c0dine/Orion/wiki/OrionDelegate)
  - [OrionBrowserExtension](https://github.com/c0dine/Orion/wiki/OrionBrowserExtension):
    The class representing a browser extension installed by the user.
    Wraps a `MozillaBrowserExtensionManifest`
  - [OrionExtensionManager](https://github.com/c0dine/Orion/wiki/OrionExtensionManager):
    Curates and manages the installation, loading, unloading, and deletion of extensions
  - [OrionTopSitesAPI](https://github.com/c0dine/Orion/wiki/OrionTopSitesAPI):
    The API class of the mozilla `topSites` api
  - [OrionUserContentController](https://github.com/c0dine/Orion/wiki/OrionUserContentController):
    The global `WKUserContentController`.
  - [OrionTabStretcherView](https://github.com/c0dine/Orion/wiki/OrionTabStretcherView):
    The view that stretches the background of the tab item to allow it to be centered in
    older operating systems but also to auto resize whenever needed as well
  - [OrionWindowController](https://github.com/c0dine/Orion/wiki/OrionWindowController):
    The main window controller for the application. Handles all interactions between the user and
    the webview and toolbar.
  - [OrionMenu](https://github.com/c0dine/Orion/wiki/OrionMenu)
  - [OrionSearchField](https://github.com/c0dine/Orion/wiki/OrionSearchField):
    A custom search field made for responding to navigation like the
    safari search fields
  - [OrionSearchFieldController](https://github.com/c0dine/Orion/wiki/OrionSearchFieldController):
    The controller that manages and maintains an `OrionSearchField`
  - [OrionTabbedLocationViewController](https://github.com/c0dine/Orion/wiki/OrionTabbedLocationViewController):
    This hold all of our `OrionSearchTabFields` and connects them up by receiving their events
    and forwarding them to each-other. As this is like a controlled proxy service however, raw events
    are not completely forwarded, but translated into the events needed to allow all of the tabs to update
    synchronously.
  - [OrionBrowserExtensionError](https://github.com/c0dine/Orion/wiki/OrionBrowserExtensionError):
    A generic error object for use when loading and managing a browser extension
  - [OrionWindowType](https://github.com/c0dine/Orion/wiki/OrionWindowType):
    Orion window types
  - [MozillaBrowserExtensionManifest](https://github.com/c0dine/Orion/wiki/MozillaBrowserExtensionManifest):
    The manifest format for the browser extension
  - [BrowserAction](https://github.com/c0dine/Orion/wiki/BrowserAction):
    The object specifying what gets loaded when the user clicks the popup button
    corresponding your extension
  - [OptionsUI](https://github.com/c0dine/Orion/wiki/OptionsUI)

# Protocols

  - [OrionTabbedLocationViewControllerDelegate](https://github.com/c0dine/Orion/wiki/OrionTabbedLocationViewControllerDelegate):
    The delegate responsible for managing the `OrionTabbedLocationViewController` and
    responding to changes in forground context
  - [OrionSearchFieldControllerDelegate](https://github.com/c0dine/Orion/wiki/OrionSearchFieldControllerDelegate):
    The delegate responsible for managing the `OrionSearchFieldController` and
    forwarding foreground requests to a `OrionTabbedLocationViewControllerDelegate`
  - [OrionSearchFieldDelegate](https://github.com/c0dine/Orion/wiki/OrionSearchFieldDelegate):
    The delegate responsible for responding to the `OrionSearchField` being tapped
    and forwarding the event out to parent delegates
  - [OrionBrowserExtensionDelegate](https://github.com/c0dine/Orion/wiki/OrionBrowserExtensionDelegate):
    The delegate for an `OrionBrowserExtension`. It responds to actions that are called on the
    extension if there is an action window button in the toolbar.
  - [OrionWindowResizeDelegate](https://github.com/c0dine/Orion/wiki/OrionWindowResizeDelegate):
    Used when the window gets a `windowWillResize` event called on it.
    This allows views relying on the windows size to resize their constraints
    before anything happens
  - [OrionBaseAPI](https://github.com/c0dine/Orion/wiki/OrionBaseAPI):
    The base API interface that is used to register with a webview

# Global Variables

  - [firefoxUA](https://github.com/c0dine/Orion/wiki/firefoxUA):
    The user agent to use when accessing a firefox extension download page
  - [app](https://github.com/c0dine/Orion/wiki/app)
  - [delegate](https://github.com/c0dine/Orion/wiki/delegate)
  - [menu](https://github.com/c0dine/Orion/wiki/menu)

# Extensions

  - [FileManager](https://github.com/c0dine/Orion/wiki/FileManager)
  - [NSColor](https://github.com/c0dine/Orion/wiki/NSColor)
  - [NSToolbarItem.Identifier](https://github.com/c0dine/Orion/wiki/NSToolbarItem_Identifier)
  - [String](https://github.com/c0dine/Orion/wiki/String)
  - [WKUserScript](https://github.com/c0dine/Orion/wiki/WKUserScript)
