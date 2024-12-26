# Get Started

To integrate with the Airer SDK, you can use our CDN link or import it via npm:

`npm install airer`

Or include it directly in your HTML:

```js
<script src="https://airer.zymono.com/sdk.js"></script>
```

To report an error using the SDK or npm, include the following in your JavaScript code:

```js
// Import Airer SDK
const Airer = require('airer'); // Only required if using NPM

// Initialize Airer instance with API URL and token
const airer = new Airer('your-authorization-token');

// Use the `report` function
airer.report(
    { message: 'Test Error', stack: 'Test Stack' }, // ErrorConstructor use default js error
    { additional: 'This is extra context data.' } // Additional data
)
.then((reportID) => {
    console.log('Error report submitted successfully. Report ID:', reportID);
})
.catch((error) => {
    console.error('Error while submitting report:', error.message);
});
```

## Authorization

You can find your authorization token [here](https://airer.vercel.app/portal/integrate.html)