We call "Model" an entity (Object or Array) continuously synchronized with the API via the [Event Manager](https://github.com/ProtonMail/proton-shared/blob/master/lib/eventManager/eventManager.js).

### Existing models

* Addresses `useAddresses`
* ContactEmails `useContactEmails`
* Domains `useDomains`
* Labels `useLabels`
* Filters `useFilters`
* MailSettings `useMailSettings`
* Members `useMembers`
* Organization `useOrganization`
* Subscription `useSubscription`
* User `useUser`
* UserSettings `useUserSettings`


### How to use a model?

Example with `Addresses`:

``` jsx
import { Loader, useAddresses } from 'react-components';

const MyComponent = () => {
    const [addresses, loading] = useAddresses();

    if (loading) {
        return <Loader />;
    }

    return addresses.map(({ Email }) => Email).toString();
};

export default MyComponent;
```

### How to add a new model?

All models are listed [here](https://github.com/ProtonMail/proton-shared/tree/master/lib/models).

[Example with Filters model](https://github.com/ProtonMail/proton-shared/pull/9/files)

### How it works?