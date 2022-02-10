To test es5, make a html file (ie tmp.thml)

`<body>`
`<script src="consent-banner.es5.js"></script>`
`<script>`
`BarnardosConsent(`
  `{`
    `'gtmCode': 'GTM-123456',`
    `'privacyURL': 'https://ww.bbc.co,uk',`
    `'cookieURL': 'https://www.google.com'`
  `}`
`);`
`</script>`
`</body>`

Open this file, hover all the buttons and you should see the different website names, click accept button to see the gtm in the script in the inspect tab

