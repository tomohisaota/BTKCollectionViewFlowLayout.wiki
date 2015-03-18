# Alignment Option

## property
Use propery to control alignment for all sections.

```objc
/** Default Horizontal Alignment , use delegate for per-section control*/
@property(nonatomic,assign,readwrite) UIControlContentHorizontalAlignment horizontalAlignment;

/** Default Vertical Alignment , use delegate for per-section control*/
@property(nonatomic,assign,readwrite) UIControlContentVerticalAlignment verticalAlignment;
```

## Delegate

Or use delegate methods to control alignment per section.

```objc
/** Horizontal Alignment for each section*/
- (UIControlContentHorizontalAlignment)collectionView:(UICollectionView *)collectionView
                                               layout:(UICollectionViewLayout*)collectionViewLayout
                        horizontalAlignmentForSection:(NSInteger)section;

/** Vertical Alignment for each section*/
- (UIControlContentVerticalAlignment)collectionView:(UICollectionView *)collectionView
                                             layout:(UICollectionViewLayout*)collectionViewLayout
                        verticalAlignmentForSection:(NSInteger)section;
```

# Sticky Header / Footer

Use sticky view option to keep section header/footer visibile when there's any item.

```objc
/** Sticky Header Views */
@property(nonatomic,assign,readwrite) BOOL shouldStickHeaderViews;

/** Sticky Footer Views */
@property(nonatomic,assign,readwrite) BOOL shouldStickFooterViews;
```

# Additional Supplemental Views

## Body Supplemental View
Body supplemental view goes behind item area.

```objc
/** Element Kind for Body Supplimental View*/
@property(nonatomic,copy,readwrite) NSString *collectionElementKindSectionBody;
```

## Background Supplemental View
Background supplemental view goes behind header/body/footer view.

```objc
/** Element Kind for Background Supplimental View*/
@property(nonatomic,copy,readwrite) NSString *collectionElementKindSectionBackground;
```

# Other Options

## shouldAlignToPointGrid option
When enabled, item positions are aligned to point grid.

```objc
/** Align items to point grid. Useful for non retina device */
@property(nonatomic,assign,readwrite) BOOL shouldAlignToPointGrid;
```