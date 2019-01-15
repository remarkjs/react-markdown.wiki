```abc
import Markdown from "react-markdown";
import React, {Component} from "react";
export default class Markdowner extends Component {
   state={
        value:
            `# 在新窗口打开链接


*  [百度](https://baidu.com/{:target="_blank"})
        `
    };
    render(){
     return <Markdown source={this.state.value}
                                      transformLinkUri={(uri)=>{
                                          const reg=/\{:target="_(\w)+"\}/g;
                                          return uri.replace(reg,"");
                                      }}
                                      linkTarget={
                                (item)=>{
                                    const reg=/\{:target="_\w+"\}/g;
                                    const textReg=/_\w+/g;
                                    if(reg.test(item))
                                    {
                                        return item.match(textReg)[0];
                                    }
                                }
                            }/>
      }
}
```

