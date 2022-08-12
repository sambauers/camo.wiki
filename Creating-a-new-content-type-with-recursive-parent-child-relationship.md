```typescript
import type { MigrationFunction } from 'contentful-migration'

const migrationFunction: MigrationFunction = function (migration) {
  // create the page content type
  const page = migration.createContentType('page').name('Page')

  // create a required title field
  page.createField('title').type('Symbol').name('Title').required(true)
  page.displayField('title')

  // create a parent page field which links back to this content type
  page
    .createField('parentPage')
    .type('Link')
    .linkType('Entry')
    .name('Parent page')
    .validations([
      {
        linkContentType: ['page'],
      },
    ])

  // create a text content field
  page.createField('content').type('Text').name('Content')
}

export = migrationFunction
```