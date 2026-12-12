
# Taskade

Displays open tasks, by project.
A Taskade personal access token will be needed as well as the project IDs of each project you'd like to browse.

***note:** Create a personal access token in Taskade under Settings > API (https://www.taskade.com/settings/api). To get the ID of a Taskade project, open the project in the webapp. You'll see a URL like this: `https://www.taskade.com/d/<project-id>`. That last piece will be the project ID.*


## Configuration

```yaml
taskade:
  enabled: true
  apiKey: "tskdp_***********************************"
  position:
    top: 0
    left: 2
    height: 1
    width: 1
  projects:
    - a1B2c3D4e5F6g7H8
    - i9J0k1L2m3N4o5P6
  refreshInterval: 1h
```

## Attributes

<table>
    {% include "attributes/table_header.md" %}

    <tbody>
        {% with name="Taskade", envvar="WTF_TASKADE_TOKEN" %}
            {% include "attributes/apikey.md" %}
        {% endwith %}

        {% with name="projects", desc="An array of Taskade project IDs.", value="The string ID of the project." %}
            {% include "attributes/custom.md" %}
        {% endwith %}
    </tbody>
</table>

## Keyboard

<table>
  {% include "keyboard/table_header.md" %}

  <tbody>
    {% include "keyboard/foreslash.md" %}

    {% set esc="Remove focus from the selected item" %}
    {% include "keyboard/esc.md" %}

    {% include "keyboard/spacer.md" %}

    {% set c="Complete current item" %}
    {% include "keyboard/c.md" %}

    {% set d="Delete current item" %}
    {% include "keyboard/d.md" %}

    {% set h="Show the previous project" %}
    {% include "keyboard/h.md" %}

    <tr>
        <td><code>j</code></td>
        <td>Select the previous item in the list</td>
    </tr>
    <tr>
        <td><code>k</code></td>
        <td>Select the next item in the list</td>
    </tr>

    {% set l="Show the next project" %}
    {% include "keyboard/l.md" %}

    {% set u="Clear the current selection" %}
    {% include "keyboard/u.md" %}

    {% include "keyboard/spacer.md" %}

    {% set arrowBack="Show the previous project" %}
    {% include "keyboard/arrowBack.md" %}

    {% set arrowFore="Show the next project" %}
    {% include "keyboard/arrowFore.md" %}

    {% include "keyboard/arrowDown.md" %}
    {% include "keyboard/arrowUp.md" %}
  </tbody>
</table>

{% set src="todo_plus" %}
{% include "src_path.md" %}
