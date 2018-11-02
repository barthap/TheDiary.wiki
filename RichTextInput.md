`RichTextInput` is a component allowing to edit _markdown_ syntax in wysiwyg editor. It is SSR-friendly,
it lazy-loads the 3rd party [React-RTE](https://github.com/sstur/react-rte) library only on client side.

More can be found on the [library website](https://github.com/sstur/react-rte).

## Usage
### Component props
```typescript
interface RichTextInputProps {
    label: string;
    initialValue?: string;
    valueHandler?: (func: (type: string) => string) => void; // DEPRECATED
}
```

### Accessing content
The component, unlike other input components, does not use `value` and `onChange` properties to handle
value. Initial value is passed using `initialValue` property, and current value cannot be accessed directly
using `onChange` event, because it would strongly affect performance _(it would trigger Markdown render
each time user is typing)_.

_The current editor value **SHOULD ONLY** be accessed when really needed (for example when form is saved)!_

There are two possible ways to get editor value:

#### 1. Using React references _(recommended)_

You can create [React reference](https://reactjs.org/docs/refs-and-the-dom.html) and then
call `getStringValue(type: 'markdown' | 'html')` using the reference:
```typescript
import * as React from 'react';
import RichTextInput from  "components/ui/Form/RichTextInput";

class SomeFormComponent extends React.Component<{}> {
    private readonly editorRef: React.RefObject<RichTextInput>;

    constructor(props: Readonly<{}>) {
        super(props);
        
        this.editorRef = React.createRef();    //create React reference
        this.handleSave = this.handleSave.bind(this);
    }

    render() {
        return <Form title="Some form with Rich Edit" onSaveClick={this.handleSave} >
            <RichTextInput label="Editor" initialValue="**Hello world!**" ref={this.editorRef} />
        </Form>;
    }

    private handleSave() {
       //use the reference only when updated content is needed
       const renderedMarkdown = this.editorRef.current.getStringValue('markdown');
       console.log("Editor rendered", renderedMarkdown);
    }
}
```

#### 2. Using valueHandler property (deprecated):
It is also possible to pass a handler function to a `valueHandler` property,
the component will pass to it as first param another function - content getter,
which chan then be called to access rendered value.

```typescript
class AnotherFormComponent extends React.Component<{}> {
    //declare the content getter function
    private contentGetter: (type: 'markdown' | 'html') => string;

    constructor(props: Readonly<{}>) {
        super(props);
        
        this.contentGetter = null;
        this.handleSave = this.handleSave.bind(this);
        this.getEditorHandler = this.getEditorHandler.bind(this);
    }

    render() {
        return <Form title="A form with Rich Edit" onSaveClick={this.handleSave} >
            <RichTextInput label="Editor" valueHandler={this.getEditorHandler} />
        </Form>;
    }

    //this will be called in RichTextInput's constructor
    private getEditorHandler(func: (type: string) => string) {
        this.contentGetter = func;
    }

    private handleSave() {
       //use the content getter function
       const renderedMarkdown = this.contentGetter('markdown');
       console.log("Editor rendered", renderedMarkdown);
    }
}
```

