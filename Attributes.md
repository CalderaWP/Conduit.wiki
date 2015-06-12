Node creation
* `data-add-node="node.path"`
 * `data-node-default="value"` | `data-node-default='{ "param" : "value" }'`
* `data-set-node="node.point value"` | `data-set-node="{{@contextPath}} value"`
* `data-rename-node="node.point.oldname node.point.newname"
* `data-remove-node="node.to.remove"` | `data-remove-node="{{@contextPath}}.point"`
* `data-temp-node="temp.node.point value"` | `data-temp-node="{{@contextPath}}.name value"`
* `data-confirm="Are you sure?"` | confirm dialog before doing. 

Event handling
* `class="conduit" data-event="change" data-add-node="new"` //sets the event type
* `data-add-node="new"` // event is click by default

Node minipulation
* any input with a `name="{{:name}}[param]"` will minipulate `param` within context.

Rebuilding UI
* `data-live-sync="true"` on inputs will rebuild the UI with the new value
* `data-live-sync="event"` will rebuild UI when element recieves specified event like `click` or `blur` 

Helpers
* `data-auto-focus="true"` sets a field to autofocus on UI build
* `data-auto-focus="select"` sets field to autofocus and select content.
* `data-master="element selector"` sets field | element content to change when master element is changed.
* `data-format="slug | key"` field input is sanitized to lowercase alphanumeric characters with spaces as _. type `key` spaces are -
* `data-sync="selector"` on field, when content is changed, specified element selector is modified to the same content. 