### Models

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

### How it works?