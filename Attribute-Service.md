# Attribute service
that [service](https://github.com/adobe/adobe-dx/blob/master/bundles/core/src/main/java/com/adobe/dx/domtagging/AttributeService.java) is an implementation of [Abstract Worker Manager](https://github.com/adobe/adobe-dx/blob/master/bundles/core/src/main/java/com/adobe/dx/utils/AbstractWorkerManager.java) and allows one component to get contextual set of attributes for its usage. We do a specific case of `class` attribute as it's very likely more than one item contributes to its value. 
you can use attribute map API with `data-sly-attribute` while class one needs to be appended to an eventually existing String value.
## Concept
will look at component's specific [CA Config attributeWorkers](https://github.com/adobe/adobe-dx/blob/master/apps/docs/content/jcr_root/conf/dx-docs/_sling_configs/apps/dx/structure/components/flex/.content.xml#L5) for worker sequence, and if those workers are [registered](https://github.com/adobe/adobe-dx/tree/master/apps/docs/app/jcr_root/apps/dx-docs/configs/config)
they will be executed twice:
- once to get specific attributes,
- once to get specific classes
## Available Workers
### Spacing
generates a set of classes for padding and margin

### AuthorVh (available with admin app)
generates a set of attributes for fixing in editor mode vertical height issue.
