```
# Reset to Standard Configuration Extension

This extension resets the visibility of all layers in an Inkscape document to a predefined standard configuration.

## Code Explanation

### Imports and Class Definition

```python
import inkex
import datetime

class ResetToStdConfig(inkex.Effect):
    def __init__(self):
        inkex.Effect.__init__(self)
        self.log_file = 'extension_log.txt'
        self.enable_logging = True
```

*   **`import inkex`**: Imports the `inkex` module for interacting with Inkscape.
*   **`import datetime`**: Imports the `datetime` module for logging timestamps.
*   **`class ResetToStdConfig(inkex.Effect)`**: Defines the extension class, inheriting from `inkex.Effect`.
    *   **`__init__(self)`**: Initializes the extension and sets up logging.

### Main Function (`effect()`)

```python
    def effect(self):
        if self.enable_logging:
            with open(self.log_file, 'a') as f:
                f.write(f"--- ResetToStdConfig ---\n")
                f.write(f"{datetime.datetime.now()}\n")

        svg = self.document.getroot()

        # Hide all layers initially
        for layer in self.get_all_layers(svg):
            self.set_layer_visibility(layer, False)
            self.print_to_log(f"Hid layer: {layer.get(inkex.addNS('label', 'inkscape'))}")

        # Identify and show standard layers and their parents
        for layer in self.get_all_layers(svg):
            if "(STD)" in layer.get(inkex.addNS('label', 'inkscape'), ''):
                self.set_layer_visibility(layer, True)
                self.print_to_log(f"Showed layer: {layer.get(inkex.addNS('label', 'inkscape'))}")
                self.show_parent_layers(layer)

        # Update the SVG document
        self.document.write(self.options.input_file)

        if self.enable_logging:
            with open(self.log_file, 'a') as f:
                f.write('\n\n')
```

*   **`effect(self)`**: This is the main function that is executed when the extension is run.
    *   Logs the start of the function call with the extension name and timestamp.
    *   Gets the root element of the SVG document (`svg`).
    *   Hides all layers initially by calling `self.set_layer_visibility(layer, False)` for each layer.
    *   Identifies standard layers (those with "(STD)" in their label) and makes them visible by calling `self.set_layer_visibility(layer, True)`.
    *   Calls `self.show_parent_layers(layer)` to make the parent layers of standard layers visible as well.
    *   Saves the changes to the SVG document.
    *   Logs the end of the function call.

### Helper Functions

```python
    def get_all_layers(self, svg):
        """Recursively finds all layers in the SVG document."""
        layers = []
        for element in svg:
            if element.get(inkex.addNS('groupmode', 'inkscape')) == 'layer':
                layers.append(element)
                layers.extend(self.get_all_layers(element))  # Recursively check sub-layers
        return layers

    def set_layer_visibility(self, layer, visible):
        """Sets the visibility of a layer."""
        if visible:
            layer.set('style', 'display:inline;')
        else:
            layer.set('style', 'display:none;')

    def show_parent_layers(self, layer):
        """Recursively makes all parent layers of a layer visible."""
        parent = layer.getparent()
        if parent is not None and parent.get(inkex.addNS('groupmode', 'inkscape')) == 'layer':
            self.set_layer_visibility(parent, True)
            self.print_to_log(f"Showed parent layer: {parent.get(inkex.addNS('label', 'inkscape'))}")
            self.show_parent_layers(parent)

    def print_to_log(self, message):
        """Prints a message to the log file if logging is enabled."""
        if self.enable_logging:
            with open(self.log_file, 'a') as f:
                f.write(message + '\n')
```

*   **`get_all_layers(self, svg)`**: This function recursively finds all layers in the SVG document.
*   **`set_layer_visibility(self, layer, visible)`**: This function sets the visibility of a layer by modifying its `style` attribute.
*   **`show_parent_layers(self, layer)`**: This function recursively makes all parent layers of a given layer visible.
*   **`print_to_log(self, message)`**: This function writes messages to the log file if logging is enabled.

