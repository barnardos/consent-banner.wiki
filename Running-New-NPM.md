Do this from the main branch (remember to do git pull so your changes are there)

1. `npm login` (use login details from 1Password)
2. `npm version patch` (this changes last number) or `npm version minor` (this changes the middle number) or `npm version major` (this changes the first number)
3. `npm publish`

Make sure your changes have been updated by clicking on
https://www.npmjs.com/package/@barnardoswebteam/consent-banner?activeTab=code

Then give ticket to QA tester to test