Was debugging this with someone:

```
<.form for={@form} phx-change="validate" phx-submit="save">
  ...
  <button phx-click="something">Add field</button>
  <.actions>
    <buton>Submit</button>
  </.actions>
</.form>
```

We found that clicking "Add field" was submitting the form. 

HTML `<button>` without a `type` attribute will by default act as `<button type="submit">`. So clicking "Add field" was calling both the "something" handler and the phx-submit handler. The workaround should be to use `<button type="button">Add field</button>`