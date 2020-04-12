# Documentation

### Content
* [useFormatMoney](https://github.com/irhamputra/react-use-pkg/wiki/Docs#useformatmoney)
* [useZipCode](https://github.com/irhamputra/react-use-pkg/wiki/Docs#useformatmoney)

#### useFormatMoney
```jsx
import { useFormatMoney } from 'react-use-pkg';

const Component = () => {
   const [value, setFormat] = useFormatMoney()

   return (
      <div>
         {value}
         <button onClick(() => setFormat(1000000, 'us', 'USD'))>Format money!</button>
      </div>
   )

}
```
