# Core Concepts

Understanding the core concepts of MvRAdaptiveCards will help you build powerful and maintainable cards.

## Card Structure

An Adaptive Card has a hierarchical structure:

```
AdaptiveCard
├── Elements (Text, Images, Inputs, etc.)
├── Containers (Group elements)
│   └── Elements
└── Actions (Buttons, Submit, etc.)
```

### Basic Structure Example

```powershell
New-AdaptiveCard {
    # Header
    New-CardTextBlock -Text "Card Title" -Size Large -Weight Bolder
    
    # Content
    New-CardContainer -Items {
        New-CardTextBlock -Text "Content goes here"
    }
    
    # Actions
    New-CardActionSet -Actions {
        New-CardActionSubmit -Title "Submit"
    }
}
```

## Elements vs Containers vs Actions

### Elements

Elements are the building blocks of a card. They display content but don't contain other elements.

**Common Elements:**
- `New-CardTextBlock` - Display text
- `New-CardImage` - Display images
- `New-CardIcon` - Display Fluent UI icons
- `New-CardRichTextBlock` - Rich formatted text
- `New-CardProgressBar` - Progress indicators
- `New-CardBadge` - Status badges
- Charts: `New-CardChartDonut`, `New-CardChartGauge`, `New-CardChartHorizontalBar`

**Input Elements:**
- `New-CardInputText` - Text input
- `New-CardInputNumber` - Number input
- `New-CardInputDate` - Date picker
- `New-CardInputTime` - Time picker
- `New-CardInputToggle` - Checkbox/toggle
- `New-CardInputChoiceSet` - Radio buttons/dropdowns

### Containers

Containers hold and organize other elements. They provide layout and grouping.

**Common Containers:**
- `New-CardContainer` - General container with `-Items { }`
- `New-CardColumnSet` - Multi-column layout with `-Columns { }`
- `New-CardColumn` - Single column (inside ColumnSet)
- `New-CardFactSet` - Key-value pairs
- `New-CardTable` - Tabular data
- `New-CardImageSet` - Image gallery
- `New-CardActionSet` - Group of actions

### Actions

Actions provide interactivity. They respond to user clicks.

**Common Actions:**
- `New-CardActionSubmit` - Submit form data
- `New-CardActionOpenUrl` - Open URL in browser
- `New-CardActionOpenUrlDialog` - Open URL in modal dialog
- `New-CardActionToggleVisibility` - Show/hide elements
- `New-CardActionShowCard` - Expand to show another card

## Scriptblock Pattern

The module uses scriptblocks for hierarchical structure:

```powershell
# Parent element
New-CardContainer -Items {
    # Child elements inside scriptblock
    New-CardTextBlock -Text "Child 1"
    New-CardTextBlock -Text "Child 2"
    
    # Nested container
    New-CardColumnSet -Columns {
        New-CardColumn -Items {
            New-CardTextBlock -Text "In column"
        }
    }
}
```

### Why Scriptblocks?

- **Natural hierarchy** - Nesting reflects structure
- **Readable** - Easy to understand card layout
- **Maintainable** - Changes are localized
- **PowerShell native** - Familiar syntax

## Template System

Templates allow dynamic content using `{{placeholder}}` syntax:

### Basic Templates

```powershell
$data = @{
    name = "John Doe"
    email = "john@example.com"
}

New-AdaptiveCard {
    New-CardTextBlock -Text "Welcome {{name}}!" -Size Large
    New-CardTextBlock -Text "Email: {{email}}"
} | Build-CardFromTemplate -Data $data | Get-CardResponse -ViewMethod EdgeApp
```

### Conditional Templates

```powershell
New-AdaptiveCard {
    New-CardTextBlock -Text "Status: !{{if status=='active'}}Active!{{else}}Inactive!{{/if}}"
}
```

### Template Tags

- `{{variable}}` - Simple substitution
- `!{{if condition}}...!{{/if}}` - Conditional content
- `!{{if condition}}...!{{else}}...!{{/if}}` - If-else
- `!{{each items}}...!{{/each}}` - Loops

## Styling and Themes

### Text Styling

```powershell
New-CardTextBlock -Text "Styled Text" `
    -Size Large `
    -Weight Bolder `
    -Color Good `
    -HorizontalAlignment Center `
    -Wrap
```

**Sizes:** `Small`, `Default`, `Medium`, `Large`, `ExtraLarge`

**Weights:** `Lighter`, `Default`, `Bolder`

**Colors:** `Default`, `Dark`, `Light`, `Accent`, `Good`, `Warning`, `Attention`

### Container Styling

```powershell
New-CardContainer -Items {
    New-CardTextBlock -Text "Content"
} -Style Emphasis -Separator -Spacing Medium
```

**Styles:** `Default`, `Emphasis`, `Good`, `Warning`, `Attention`, `Accent`

**Spacing:** `None`, `Small`, `Default`, `Medium`, `Large`, `ExtraLarge`, `Padding`

### Rich Text Formatting

```powershell
New-CardRichTextBlock -Text @"
This is {{bold}}bold text{{/bold}} and this is {{color:Good}}green text{{/color}}.
You can {{italic}}combine{{/italic}} {{bold}}{{color:Accent}}multiple{{/color}}{{/bold}} styles.
"@
```

**Supported tags:**
- Style: `{{bold}}`, `{{italic}}`, `{{strikethrough}}`, `{{underline}}`
- Color: `{{color:Good}}`, `{{color:Warning}}`, etc.
- Size: `{{large}}`, `{{small}}`, `{{size:ExtraLarge}}`
- Font: `{{monospace}}`

## Layout Patterns

### Single Column (Default)

```powershell
New-AdaptiveCard {
    New-CardTextBlock -Text "Item 1"
    New-CardTextBlock -Text "Item 2"
    New-CardTextBlock -Text "Item 3"
}
```

### Multi-Column Layout

```powershell
New-AdaptiveCard {
    New-CardColumnSet -Columns {
        New-CardColumn -Width "Auto" -Items {
            New-CardImage -Url "icon.png" -Size Small
        }
        New-CardColumn -Width "Stretch" -Items {
            New-CardTextBlock -Text "Title" -Weight Bolder
            New-CardTextBlock -Text "Description" -Wrap
        }
    }
}
```

### Key-Value Display

```powershell
New-AdaptiveCard {
    New-CardFactSet -Facts @{
        "Name" = "John Doe"
        "Email" = "john@example.com"
        "Status" = "Active"
    }
}
```

## Element Visibility

Control element visibility dynamically:

### Initial Visibility

```powershell
New-AdaptiveCard {
    New-CardContainer -Id "Details" -Hidden -Items {
        New-CardTextBlock -Text "Hidden by default"
    }
    
    New-CardActionSet -Actions {
        New-CardActionToggleVisibility -Title "Show Details" -TargetElements "Details"
    }
}
```

### Toggle Visibility

```powershell
New-AdaptiveCard {
    New-CardContainer -Id "Page1" -Items {
        New-CardTextBlock -Text "Page 1"
        New-CardActionSet -Actions {
            New-CardActionToggleVisibility -Title "Next" -TargetElements "Page1", "Page2"
        }
    }
    
    New-CardContainer -Id "Page2" -Hidden -Items {
        New-CardTextBlock -Text "Page 2"
        New-CardActionSet -Actions {
            New-CardActionToggleVisibility -Title "Back" -TargetElements "Page1", "Page2"
        }
    }
}
```

## Data Flow

Understanding how data flows through the module:

```powershell
# 1. Build card structure
$card = New-AdaptiveCard {
    New-CardInputText -Id "input1"
}

# 2. Display and capture response
$response = $card | Get-CardResponse -ViewMethod EdgeApp

# 3. Process response
if ($response) {
    Write-Host "User entered: $($response.input1)"
}
```

### Response Object

When a card is submitted, `Get-CardResponse` returns a hashtable with:
- Input IDs as keys
- User-entered values as values
- Action data (if provided with `-Data` parameter)

## Best Practices

1. **Use IDs consistently** - Especially for inputs and toggle targets
2. **Provide labels** - Always label input fields for accessibility
3. **Validate inputs** - Use `-IsRequired`, `-Regex`, `-MinLength`, `-MaxLength`
4. **Organize with containers** - Group related elements
5. **Use appropriate spacing** - Control visual separation
6. **Test responsively** - Cards should work at different widths
7. **Handle responses** - Always check if response is not null
8. **Use templates for dynamic content** - Separate data from structure

## Next Steps

- See real-world examples in [Examples Gallery](Examples-Gallery)
- Explore all functions in [Function Reference](Function-Reference)
- Learn advanced techniques in [Advanced Topics](Advanced-Topics)

---

[← Back to Getting Started](Getting-Started) | [Next: Examples Gallery →](Examples-Gallery)
