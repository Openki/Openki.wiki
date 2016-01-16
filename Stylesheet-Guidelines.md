* Use the custom mixins found in client/styles/mixins, especially .grid() and .grid-offset()
* Use variables (defined in client/styles/colors/colors.variables.import.less) for colors
* Use the following order for statements and nested rules:

```Less
.example {
    // 1. mixins
    .transition(0.5s);
    // 2. style statements (a-z)
    background: @default-bg;
    color: @default-text;
    
    // 3. pseudo-elements
    &:hover {
        background: @brand-primary;
    }

    // 4. appended classes & IDs
    &.grey_examples,
    &#my_example {
        background: @default-grey;
    }

    // 5. nested directives
    @media (min-width: 768px) {
        background: none;
    }

    // 6. nested elements
    .example_child {
        background: @brand-warning;
    }
}
```