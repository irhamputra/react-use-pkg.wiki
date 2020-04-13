# Documentation

## Content
* [useFormatMoney](https://github.com/irhamputra/react-use-pkg/wiki/Docs#useformatmoney)
* [useZipCode](https://github.com/irhamputra/react-use-pkg/wiki/Docs#usezipcode)
* [useFetchWithCORS](https://github.com/irhamputra/react-use-pkg/wiki/Docs#usefetchwithcors)

### useFormatMoney

setFormat(params):

* `amount` type number
* `locale` type string (Popular locale: 'id' for Indonesia, 'us' for United States, 'de' for Germany)
* `currency` type string ('EUR', 'IDR, 'USD') 

> You can format your number from your input field

```jsx
import { useFormatMoney } from 'react-use-pkg';

const Component = () => {
   const {value, setFormat} = useFormatMoney()

   return (
      <div>
         <button onClick(() => setFormat(1000000, 'us', 'USD'))>Format money!</button>
         {value}
      </div>
   )
}
```

### useZipCode

This hooks has asnyc function, so it might be a take a while to processed.

> Available only in Germany ('de') and US ('us')

```jsx
import { useZipCode } from 'react-use-pkg';

const Component = () => {
   const {value, setCodeCountry} = useZipCode()

   return (
      <div>
         <button onClick(() => setCodeCountry('de', 04177))>Get data</button>
         {JSON.stringify(value, null, 2)}
      </div>
   )
}
```

### useFetchWithCORS

If you have struggle with CORS already, this hooks will fix it in client

```jsx
import { useFetchWithCORS } from 'react-use-pkg';

const Component = () => {
   const {data, setURI} = useFetchWithCORS()

   return (
      <div>
         <button onClick(() => setURI('yourTroubleURI.com'))>Get data</button>
         {JSON.stringify(data, null, 2)}
      </div>
   )
}
```
