# Inline Style service
that [service](https://github.com/adobe/adobe-dx/blob/master/bundles/core/src/main/java/com/adobe/dx/inlinestyle/InlineStyleService.java) is an implementation of [Abstract Worker Manager](https://github.com/adobe/adobe-dx/blob/master/bundles/core/src/main/java/com/adobe/dx/utils/AbstractWorkerManager.java) and allows one component to get inline style that would be contextual to its usage. You should really consider using classes first, and leave styling to CSS, but in case of combinatory explosion of styling possibilities, this allows you clean management of a `<style>` tag next to your component.
## Concept
will look at component's specific [CA Config](https://github.com/adobe/adobe-dx/blob/master/apps/docs/content/jcr_root/conf/dx-docs/_sling_configs/apps/dx/structure/components/flex/.content.xml#L4) for worker sequence, and if those workers are [registered](https://github.com/adobe/adobe-dx/tree/master/apps/docs/app/jcr_root/apps/dx-docs/configs/config)
they will be executed twice:
- once to get specific css *declarations* specific to the actual breakpoint (e.g. `color: white;`),
- once to get specific css *rules* specific to a breakpoint (e.g. ` p { color: white;}`)
## Available Workers
### Background
sets `background-image`, `background-site`, `background-position`, `background-color` rules (see [unit test](https://github.com/adobe/adobe-dx/blob/master/bundles/core/src/test/java/com/adobe/dx/inlinestyle/internal/BackgroundTest.java) for all details around usage)
### Border
sets `border` and `border-radius` rules (see [unit test](https://github.com/adobe/adobe-dx/blob/master/bundles/core/src/test/java/com/adobe/dx/inlinestyle/internal/BorderTest.java) for all details around usage)
### Color
sets `color` rule (see [unit test](https://github.com/adobe/adobe-dx/blob/master/bundles/core/src/test/java/com/adobe/dx/inlinestyle/internal/ColorTest.java) for usage)
### Shadow
sets `box-shadow` rule (see [unit test](https://github.com/adobe/adobe-dx/blob/master/bundles/core/src/test/java/com/adobe/dx/inlinestyle/internal/ShadowTest.java) for usage)

