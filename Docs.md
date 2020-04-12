# Documentation

### Content
* useFormatMoney




#### useFormatMoney
```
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
