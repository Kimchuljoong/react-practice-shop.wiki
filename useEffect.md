## useEffect
  
useEffect는 컴포넌트가 렌더링 될 때마다 특정 작업을 실행할 수 있도록 하는 hook으로 페이지 렌더링 될 때 동작한다.  
즉 페이지가 처음 렌더링될 때도 동작한다.  
  
```javascript
import React, { useEffect } from 'react';

...
    useEffect( () => {
      let timer = setTimeout(() => {
        setAlert(false);
      }, 2000);

      return () => clearTimeout(timer);
    }, [alert]); // [] alert의 값이 변경될 때만 동작
```  

[]에 지정된 변수의 값이 변경될 때 동작하게 할 수 있음  
ex) [alert]  
  
[]에 아무것도 지정하지 않은 경우 페이지가 처음 렌더링 되었을 때만 동작하게 만들 수 있음.
