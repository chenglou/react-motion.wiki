
**`"react-loadable": "5.5.0"`**

Is still using `componentWillMount` and doesn't look like it's going to be updated. 

Github issue: https://github.com/jamiebuilds/react-loadable/pull/195

Looks like [loadable-components](https://www.smooth-code.com/open-source/loadable-components/) is the [best option](https://reactjs.org/docs/code-splitting.html#reactlazy) until `React.lazy` supports SSR. 
   

**`"react-motion": "0.5.2"`**

Is using `componentWillReceiveProps`

Issue: https://github.com/chenglou/react-motion/issues/569
PR: https://github.com/chenglou/react-motion/pull/534

**`"react-dropzone": "4.3.0"`**

Is a complete rewrite using hooks.





## Ignore / tech debt
* `"react-bootstrap": "0.32.4"`
* `"reflux-core": "1.0.0"`
* `"reflux-core": "1.0.0"`
* `"formsy-react-es6": "1.0.7"`