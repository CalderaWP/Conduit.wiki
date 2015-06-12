Node creation
* `data-add-node="node.path"`
 * `data-node-default="value"` | `data-node-default='{ "param" : "value" }'`
* `data-set-node="node.point value"` | `data-set-node="{{@contextPath}} value"`
* `data-remove-node="node.to.remove"` | `data-remove-node="{{@contextPath}}.point"`
* `data-temp-node="temp.node.point value"` | `data-temp-node="{{@contextPath}}.name value"`
* `data-confirm="Are you sure?"` | confirm dialog before doing. 
Event handling
* `class="conduit" data-event="change" data-add-node="new"` //sets the event type
* `data-add-node="new"` // event is click by default

Node minipulation
* any input with a `name="{{:name}}[param]"` will minipulate `param` within context.