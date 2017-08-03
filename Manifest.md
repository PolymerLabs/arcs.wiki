This file is auto-generated with: `$ grammkit -t md runtime/manifest-parser.peg`.


# manifest-parser.peg

## Manifest

![Manifest](./manifest-parser/Manifest.svg)

References: [eolWhiteSpace](#eolWhiteSpace), [Indent](#Indent), [SameIndent](#SameIndent), [ManifestItem](#ManifestItem)

## ManifestItem

![ManifestItem](./manifest-parser/ManifestItem.svg)

Used by: [Manifest](#Manifest)
References: [Recipe](#Recipe), [Particle](#Particle), [Import](#Import), [Schema](#Schema)

## Import

![Import](./manifest-parser/Import.svg)

Used by: [ManifestItem](#ManifestItem)
References: [whiteSpace](#whiteSpace), [id](#id), [eolWhiteSpace](#eolWhiteSpace)

## Particle

![Particle](./manifest-parser/Particle.svg)

Used by: [ManifestItem](#ManifestItem)
References: [whiteSpace](#whiteSpace), [upperIdent](#upperIdent), [id](#id), [eolWhiteSpace](#eolWhiteSpace), [IndentedText](#IndentedText)

## IndentedText

![IndentedText](./manifest-parser/IndentedText.svg)

Used by: [Particle](#Particle)
References: [Indent](#Indent), [SameOrMoreIndent](#SameOrMoreIndent), [eolWhiteSpace](#eolWhiteSpace)

## Recipe

![Recipe](./manifest-parser/Recipe.svg)

Used by: [ManifestItem](#ManifestItem)
References: [whiteSpace](#whiteSpace), [upperIdent](#upperIdent), [TagList](#TagList), [eolWhiteSpace](#eolWhiteSpace), [Indent](#Indent), [SameIndent](#SameIndent), [RecipeItem](#RecipeItem)

## RecipeItem

![RecipeItem](./manifest-parser/RecipeItem.svg)

Used by: [Recipe](#Recipe)
References: [RecipeParticle](#RecipeParticle), [RecipeView](#RecipeView), [RecipeConnection](#RecipeConnection)

## Name

![Name](./manifest-parser/Name.svg)

Used by: [RecipeParticle](#RecipeParticle), [RecipeParticleSlotConnection](#RecipeParticleSlotConnection), [RecipeView](#RecipeView)
References: [whiteSpace](#whiteSpace), [lowerIdent](#lowerIdent)

## RecipeParticle

![RecipeParticle](./manifest-parser/RecipeParticle.svg)

Used by: [RecipeItem](#RecipeItem)
References: [ParticleRef](#ParticleRef), [whiteSpace](#whiteSpace), [Name](#Name), [eolWhiteSpace](#eolWhiteSpace), [Indent](#Indent), [SameIndent](#SameIndent), [RecipeParticleItem](#RecipeParticleItem)

## RecipeParticleItem

![RecipeParticleItem](./manifest-parser/RecipeParticleItem.svg)

Used by: [RecipeParticle](#RecipeParticle)
References: [RecipeParticleConnection](#RecipeParticleConnection), [RecipeParticleSlotConnection](#RecipeParticleSlotConnection)

## RecipeParticleConnection

![RecipeParticleConnection](./manifest-parser/RecipeParticleConnection.svg)

Used by: [RecipeParticleItem](#RecipeParticleItem)
References: [lowerIdent](#lowerIdent), [whiteSpace](#whiteSpace), [Direction](#Direction), [ConnectionTarget](#ConnectionTarget), [eolWhiteSpace](#eolWhiteSpace)

## RecipeParticleSlotConnection

![RecipeParticleSlotConnection](./manifest-parser/RecipeParticleSlotConnection.svg)

Used by: [RecipeParticleItem](#RecipeParticleItem)
References: [whiteSpace](#whiteSpace), [lowerIdent](#lowerIdent), [SlotViewRef](#SlotViewRef), [Name](#Name), [eolWhiteSpace](#eolWhiteSpace)

## RecipeConnection

![RecipeConnection](./manifest-parser/RecipeConnection.svg)

Used by: [RecipeItem](#RecipeItem)
References: [ConnectionTarget](#ConnectionTarget), [whiteSpace](#whiteSpace), [Direction](#Direction), [eolWhiteSpace](#eolWhiteSpace)

## Direction

![Direction](./manifest-parser/Direction.svg)

Used by: [RecipeParticleConnection](#RecipeParticleConnection), [RecipeConnection](#RecipeConnection)

## ConnectionTarget

![ConnectionTarget](./manifest-parser/ConnectionTarget.svg)

Used by: [RecipeParticleConnection](#RecipeParticleConnection), [RecipeConnection](#RecipeConnection)
References: [upperIdent](#upperIdent), [lowerIdent](#lowerIdent), [whiteSpace](#whiteSpace), [TagList](#TagList)

## RecipeView

![RecipeView](./manifest-parser/RecipeView.svg)

Used by: [RecipeItem](#RecipeItem)
References: [whiteSpace](#whiteSpace), [ViewRef](#ViewRef), [Name](#Name), [eolWhiteSpace](#eolWhiteSpace)

## Tag

![Tag](./manifest-parser/Tag.svg)

Used by: [TagList](#TagList)

## TagList

![TagList](./manifest-parser/TagList.svg)

Used by: [Recipe](#Recipe), [ConnectionTarget](#ConnectionTarget), [TagList](#TagList), [SpaceTagList](#SpaceTagList), [ParticleRef](#ParticleRef), [ViewRef](#ViewRef), [SlotViewRef](#SlotViewRef)
References: [Tag](#Tag), [whiteSpace](#whiteSpace), [TagList](#TagList)

## SpaceTagList

![SpaceTagList](./manifest-parser/SpaceTagList.svg)

Used by: [ParticleRef](#ParticleRef), [ViewRef](#ViewRef)
References: [whiteSpace](#whiteSpace), [TagList](#TagList)

## ParticleRef

![ParticleRef](./manifest-parser/ParticleRef.svg)

Used by: [RecipeParticle](#RecipeParticle)
References: [id](#id), [SpaceTagList](#SpaceTagList), [upperIdent](#upperIdent), [TagList](#TagList)

## ViewRef

![ViewRef](./manifest-parser/ViewRef.svg)

Used by: [RecipeView](#RecipeView)
References: [id](#id), [SpaceTagList](#SpaceTagList), [TagList](#TagList)

## SlotViewRef

![SlotViewRef](./manifest-parser/SlotViewRef.svg)

Used by: [RecipeParticleSlotConnection](#RecipeParticleSlotConnection)
References: [lowerIdent](#lowerIdent), [TagList](#TagList)

## Schema

![Schema](./manifest-parser/Schema.svg)

Used by: [ManifestItem](#ManifestItem)
References: [whiteSpace](#whiteSpace), [upperIdent](#upperIdent), [eolWhiteSpace](#eolWhiteSpace), [Indent](#Indent), [SameIndent](#SameIndent), [SchemaSection](#SchemaSection)

## SchemaSection

![SchemaSection](./manifest-parser/SchemaSection.svg)

Used by: [Schema](#Schema)
References: [eolWhiteSpace](#eolWhiteSpace), [Indent](#Indent), [SameIndent](#SameIndent), [SchemaField](#SchemaField)

## SchemaField

![SchemaField](./manifest-parser/SchemaField.svg)

Used by: [SchemaSection](#SchemaSection)
References: [SchemaType](#SchemaType), [whiteSpace](#whiteSpace), [lowerIdent](#lowerIdent)

## SchemaType

![SchemaType](./manifest-parser/SchemaType.svg)

Used by: [SchemaField](#SchemaField)

## Indent

![Indent](./manifest-parser/Indent.svg)

Used by: [Manifest](#Manifest), [IndentedText](#IndentedText), [Recipe](#Recipe), [RecipeParticle](#RecipeParticle), [Schema](#Schema), [SchemaSection](#SchemaSection)

## SameIndent

![SameIndent](./manifest-parser/SameIndent.svg)

Used by: [Manifest](#Manifest), [Recipe](#Recipe), [RecipeParticle](#RecipeParticle), [Schema](#Schema), [SchemaSection](#SchemaSection)

## SameOrMoreIndent

![SameOrMoreIndent](./manifest-parser/SameOrMoreIndent.svg)

Used by: [IndentedText](#IndentedText)

## id

![id](./manifest-parser/id.svg)

Used by: [Import](#Import), [Particle](#Particle), [ParticleRef](#ParticleRef), [ViewRef](#ViewRef)

## upperIdent

![upperIdent](./manifest-parser/upperIdent.svg)

Used by: [Particle](#Particle), [Recipe](#Recipe), [ConnectionTarget](#ConnectionTarget), [ParticleRef](#ParticleRef), [Schema](#Schema)

## lowerIdent

![lowerIdent](./manifest-parser/lowerIdent.svg)

Used by: [Name](#Name), [RecipeParticleConnection](#RecipeParticleConnection), [RecipeParticleSlotConnection](#RecipeParticleSlotConnection), [ConnectionTarget](#ConnectionTarget), [SlotViewRef](#SlotViewRef), [SchemaField](#SchemaField)

## whiteSpace

![whiteSpace](./manifest-parser/whiteSpace.svg)

Used by: [Import](#Import), [Particle](#Particle), [Recipe](#Recipe), [Name](#Name), [RecipeParticle](#RecipeParticle), [RecipeParticleConnection](#RecipeParticleConnection), [RecipeParticleSlotConnection](#RecipeParticleSlotConnection), [RecipeConnection](#RecipeConnection), [ConnectionTarget](#ConnectionTarget), [RecipeView](#RecipeView), [TagList](#TagList), [SpaceTagList](#SpaceTagList), [Schema](#Schema), [SchemaField](#SchemaField)

## eolWhiteSpace

![eolWhiteSpace](./manifest-parser/eolWhiteSpace.svg)

Used by: [Manifest](#Manifest), [Import](#Import), [Particle](#Particle), [IndentedText](#IndentedText), [Recipe](#Recipe), [RecipeParticle](#RecipeParticle), [RecipeParticleConnection](#RecipeParticleConnection), [RecipeParticleSlotConnection](#RecipeParticleSlotConnection), [RecipeConnection](#RecipeConnection), [RecipeView](#RecipeView), [Schema](#Schema), [SchemaSection](#SchemaSection), [eolWhiteSpace](#eolWhiteSpace)
References: [eolWhiteSpace](#eolWhiteSpace)