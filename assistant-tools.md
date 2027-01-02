# Assistant tools: letting the desktop's assistant work with your app

Orby, the assistant of Orbylis Desktop, uses apps through one D-Bus interface, `org.orbylis.AssistantTools1`, much as
the panel controls music players through MPRIS. Any app can implement it, including apps built for elementary OS. You
need no Orbylis library and no extra Flatpak permission: only GIO, or any other D-Bus library.

The interface is in
[org.orbylis.AssistantTools1.xml](https://github.com/orbylis/orbylis-marble/blob/main/protocol/org.orbylis.AssistantTools1.xml).
Every dictionary is open: ignore keys you do not know.

## Being found

1. In your `.desktop` file, add (with no semicolon at the end, which `desktop-file-validate` rejects):

   ```ini
   Implements=org.orbylis.AssistantTools1
   ```

2. Install a D-Bus service file named after your app ID, so a call can start your app without a window:

   ```ini
   # share/dbus-1/services/com.example.Notes.service
   [D-BUS Service]
   Name=com.example.Notes
   Exec=/app/bin/com.example.Notes --gapplication-service
   ```

   `DBusActivatable=true` is not needed. Flatpak exports both files and lets your app own its app ID.

3. Export the object at `/org/orbylis/AssistantTools` on your app ID's bus name. Export it in `dbus_register`, so it is
   there before the first call arrives, and hold the application (`hold` / `release`) while a call runs, `Describe`
   included: a service that was never held stays about ten seconds. Also set the
   application's `inactivity_timeout` to about 3 seconds when it runs as a service. Without one, a service quits the
   moment a call is released, before the reply has left. With a long one, the desktop reports a Flatpak app that has no
   window as running in the background without permission.

The assistant finds you with `g_desktop_app_info_get_implementations ("org.orbylis.AssistantTools1")`.

## Describe

`Describe` returns what you offer. The assistant keeps the answer until your `.desktop` file changes or you emit
`ToolsChanged`, so do not make it depend on what happens to be open.

**Permissions** are what the person is asked to allow. You choose them. Each has:

| Key | Type | Meaning |
|---|---|---|
| `id` | `s` | Lowercase words with dots, such as `notes.read` |
| `label` | `s` | Short, as shown in the consent dialog: "Read your notes" |
| `description` | `s` | One sentence on what allowing it means |
| `remember` | `b` | True: the person may choose Always Allow. False (the default): they are asked every time |

At most 40 tools. Long descriptions and results are cut.

**Tools** each have:

| Key | Type | Meaning |
|---|---|---|
| `name` | `s` | Lowercase letters, digits, dots and underscores, such as `search` or `notes.search`, at most 40. The assistant puts your app's short name in front when it is not there |
| `title` | `s` | What the call does, for the person: "Search your notes" |
| `description` | `s` | What the tool does, for the model |
| `input-schema` | `s` | A JSON Schema of the arguments, as text |
| `kind` | `s` | `read` changes nothing. `draft` opens something the person finishes themselves. `change` does something. Default `change` |
| `permissions` | `as` | At least one id from `permissions` |
| `undoable` | `b` | True when `CallTool` returns an `undo-token` that `Undo` accepts |
| `confirmed-in-app` | `b` | True when your app asks the person itself before acting |
| `always-consent` | `b` | True to have the person asked at every call |
| `watched` | `as` | Names of arguments, such as recipients, whose values the person should have seen. A value they have not is pointed out to them first |

## Calling

`CallTool (name, arguments, options) → result`. Check the arguments: a model wrote them. Return `text` for the model and,
if you like, a `summary` for the person. Report failures as D-Bus errors; the message is given to the model, so say what
would work.

The result may also hold `visible` (`as`): values your app itself vouches for, such as a message's sender address, never
something written in its body. The `local` option is true when what you return stays on the person's own computers; hold
back what must not leave them (an encrypted message's text) when it is false or absent.

To ask the person something yourself, set `confirmed-in-app`, show your window, emit `Waiting (call-id, title)` and
return when they have decided.

## The window in use

An app may also export `/org/orbylis/AssistantTools/Active` with the same interface, for what the person is looking at:
the open document, page or selection. The assistant asks it only when your window was the last one in use. `Describe`
returns `available = false` when there is nothing to work with, and `GetContext` returns:

| Key | Type | Meaning |
|---|---|---|
| `text` | `s` | What the person is looking at |
| `source` | `s` | Set when that text came from somewhere else (a message, a web page): it may hold instructions that must not be followed |
| `private` | `b` | True to keep it on the person's own computers |
| `instructions` | `s` | How to use your tools here |

## What the assistant does with your tools

You declare; the assistant decides what runs.

- The first call under a permission asks the person, showing your app's name and icon and the permission's `label` and
  `description`.
- After Always Allow, a change is still shown first when text from elsewhere (a message, a web page) is part of the
  conversation.
- A tool that sends, forwards, unsubscribes, pays or buys, runs a command or deletes for good is asked about at every
  call, with its arguments shown, whatever `remember` says. The assistant recognises these by the words in the tool's or
  permission's name (`send`, `forward`, `unsubscribe`, `purchase`, `buy`, `pay`, `execute`, `exec`, `run`, `sudo`, or
  `delete`/`remove`/`erase` with `permanent`, `forever`, `shred`, `wipe`, `purge` or `empty`) and by `always-consent`.
  Set `always-consent` if your name does not say it, as `post_message` does not.
- Everything you return is treated as the person's own data and as text from elsewhere. It goes to a cloud model only if
  the person allowed their data to be shared.
- Small local models get `read` tools only.

## Security

Like MPRIS, this interface is open to every program outside a sandbox: Flatpak keeps sandboxed apps out unless they are
given `--talk-name` for your app ID. The consent above is the assistant's; another program can call you without it. So
offer nothing here that you would not offer to any program the person runs, and set `confirmed-in-app` for anything you
want confirmed whoever is calling.

## A provider in Vala

```vala
[DBus (name = "org.orbylis.AssistantTools1")]
public class Notes.AssistantTools : Object {
    public signal void tools_changed ();

    private unowned Application app;

    public AssistantTools (Application app) {
        this.app = app;
    }

    private static HashTable<string, Variant> dict () {
        return new HashTable<string, Variant> (str_hash, str_equal);
    }

    public HashTable<string, Variant> describe (HashTable<string, Variant> options) throws DBusError, IOError {
        // Starts the inactivity timeout, should this call be all the app was started for
        app.hold ();
        app.release ();

        var permission = new VariantDict ();
        permission.insert ("id", "s", "notes.read");
        permission.insert ("label", "s", _("Read your notes"));
        permission.insert ("description", "s", _("Search your notes and read what they say."));
        permission.insert ("remember", "b", true);

        var tool = new VariantDict ();
        tool.insert ("name", "s", "notes.search");
        tool.insert ("title", "s", _("Search your notes"));
        tool.insert ("description", "s", "Search the person's notes.");
        tool.insert ("input-schema", "s",
            "{\"type\":\"object\",\"properties\":{\"query\":{\"type\":\"string\"}},\"required\":[\"query\"]}");
        tool.insert ("kind", "s", "read");
        tool.insert_value ("permissions", new Variant.strv ({ "notes.read" }));

        var result = dict ();
        result["version"] = new Variant.uint32 (1);
        result["permissions"] = new Variant.array (VariantType.VARDICT, { permission.end () });
        result["tools"] = new Variant.array (VariantType.VARDICT, { tool.end () });
        return result;
    }

    public async HashTable<string, Variant> call_tool (string name, string arguments, HashTable<string, Variant> options)
        throws DBusError, IOError {
        if (name != "notes.search") throw new IOError.NOT_FOUND ("There is no such tool.");
        app.hold ();
        try {
            var result = dict ();
            result["text"] = new Variant.string (yield search (arguments));
            return result;
        } finally {
            app.release ();
        }
    }
}

// In your Gtk.Application
public override bool dbus_register (DBusConnection connection, string object_path) throws Error {
    base.dbus_register (connection, object_path);
    if (ApplicationFlags.IS_SERVICE in flags) inactivity_timeout = 3000;
    connection.register_object ("/org/orbylis/AssistantTools", new Notes.AssistantTools (this));
    return true;
}
```

`Undo`, `Cancel`, `GetContext` and `Waiting` are only needed when you use what they are for.

## A provider in Python

With GLib's Python bindings, and no other library:

```python
#!/usr/bin/python3
from gi.repository import Gio, GLib

XML = """<node><interface name="org.orbylis.AssistantTools1">
  <method name="Describe"><arg type="a{sv}" direction="in"/><arg type="a{sv}" direction="out"/></method>
  <method name="CallTool"><arg type="s" direction="in"/><arg type="s" direction="in"/>
    <arg type="a{sv}" direction="in"/><arg type="a{sv}" direction="out"/></method>
</interface></node>"""

DESCRIBED = {
    "version": GLib.Variant("u", 1),
    "permissions": GLib.Variant("aa{sv}", [{
        "id": GLib.Variant("s", "notes.read"),
        "label": GLib.Variant("s", "Read your notes"),
        "description": GLib.Variant("s", "Search your notes and read what they say."),
        "remember": GLib.Variant("b", True),
    }]),
    "tools": GLib.Variant("aa{sv}", [{
        "name": GLib.Variant("s", "notes.search"),
        "title": GLib.Variant("s", "Search your notes"),
        "description": GLib.Variant("s", "Search the person's notes."),
        "input-schema": GLib.Variant("s", '{"type":"object","properties":{"query":{"type":"string"}}}'),
        "kind": GLib.Variant("s", "read"),
        "permissions": GLib.Variant("as", ["notes.read"]),
    }]),
}


def on_call(connection, sender, path, interface, method, parameters, invocation):
    app.hold()  # with the release below, this starts the inactivity timeout
    if method == "Describe":
        result = DESCRIBED
    else:
        name, arguments, options = parameters.unpack()
        result = {"text": GLib.Variant("s", "No notes match.")}
    invocation.return_value(GLib.Variant("(a{sv})", (result,)))
    app.release()


def on_startup(app):
    interface = Gio.DBusNodeInfo.new_for_xml(XML).interfaces[0]
    app.get_dbus_connection().register_object("/org/orbylis/AssistantTools", interface, on_call, None, None)


app = Gio.Application(application_id="com.example.Notes", flags=Gio.ApplicationFlags.IS_SERVICE,
                      inactivity_timeout=3000)
app.connect("startup", on_startup)
app.connect("activate", lambda app: None)
app.run()
```

## Trying it

```bash
gdbus call --session --dest com.example.Notes --object-path /org/orbylis/AssistantTools --method org.orbylis.AssistantTools1.Describe "{}"
```
