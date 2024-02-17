## Referencing Objects
\* \: Reference All

.ClassName \: Reference Class

.Class1.Class2 \: Reference Multiple Classes

#Id \: Reference By Id

body \: Reference by element type
## Animating
Item:hover - Value After Hover

## Borders

## Sizing
box-sizing: border-box; Calculates Width and Height Values With Border and Padding;

vh \: Percent Size of Actual Screen Display

% \: Percent Size of Parent Element

px \: Exact Pixels Size

em \: Multiplied Relative Sizing to Your Parent Element, For Example if Your Parent is 16px Font Size - 2em is 32px

rem \: Multiplied Relative Sizing to your HTML tag

***Changing Size on Screen Scale***
@media screen and (max-width: 600px) {
  .col-25, .col-75, input[type=submit] {
    width: 100%;
    margin-top: 0;
  }
}

When Screen is Less Than 600px, Use This Stylesheet

## Aligning / Positioning
text-align: center; Aligns Text to Center of Parent

float: left; Places Elements Beside Each Other (If Possible) Instead of Stacked

word-break:break-all; Forces Strings to Break to Follow Wrapping Rules