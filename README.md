# Hi Message Browser Extension

A simple browser extension that displays a "Hi" message when clicked. This is a beginner-friendly project perfect for learning the basics of browser extension development.

## Features

- Lightweight and simple
- Displays a friendly "Hi" message in a popup
- Compatible with Chrome, Edge, and Firefox
- No permissions required

## Project Structure

```
my-first-extension/
├── manifest.json    # Extension configuration file
├── popup.html       # HTML file for the popup interface
└── README.md        # This file
```

## Installation

### For Chrome/Edge

1. Clone or download this repository to your local machine
2. Open your browser and navigate to:
   - **Chrome**: `chrome://extensions/`
   - **Edge**: `edge://extensions/`
3. Enable **Developer mode** by toggling the switch in the top right corner
4. Click the **Load unpacked** button
5. Select the folder containing the extension files
6. The extension icon should now appear in your browser toolbar

### For Firefox

1. Clone or download this repository to your local machine
2. Open Firefox and navigate to `about:debugging#/runtime/this-firefox`
3. Click **Load Temporary Add-on**
4. Navigate to the extension folder and select the `manifest.json` file
5. The extension will be loaded temporarily (it will be removed when you restart Firefox)

**Note**: For permanent installation in Firefox, you'll need to sign the extension through Mozilla's Add-on Developer Hub.

## Usage

1. After installation, look for the extension icon in your browser toolbar
2. Click the extension icon
3. A popup will appear displaying "Hi"

## Files Explained

### manifest.json
The manifest file is the blueprint of your extension. It tells the browser about your extension's name, version, and what it does.

### popup.html
This HTML file defines what appears in the popup when you click the extension icon. It includes basic styling to make the message look nice.

## Customization Ideas

Want to extend this project? Here are some ideas:

- Change the message to something else
- Add more styling with CSS
- Display the current time or date
- Add a button that does something when clicked
- Show a random quote or joke
- Add JavaScript to make it interactive

## Technologies Used

- HTML5
- CSS3
- Chrome Extension Manifest V3

## Contributing

Feel free to fork this project and submit pull requests with improvements!

## License

This project is open source and available under the MIT License.

## Resources

- [Chrome Extension Documentation](https://developer.chrome.com/docs/extensions/)
- [Firefox Extension Documentation](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions)
- [Edge Extension Documentation](https://learn.microsoft.com/en-us/microsoft-edge/extensions-chromium/)

## Author

Your Name - Feel free to reach out with questions or suggestions!