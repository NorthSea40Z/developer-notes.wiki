https://developer.android.com/jetpack/compose/text#includefontpadding_and_lineheight_apis



Example:
```
Text(
    text = APILIST.values()[index].name,
    fontSize = fontSize.sp,
    modifier = Modifier.clickable {
        viewModel.operate(this@MainActivity, index)
    }.testTag(APILIST.values()[index].name),
    style = LocalTextStyle.current.merge(
        TextStyle(
            lineHeight =  40.sp,    // <-- IMPORTANT
            platformStyle = PlatformTextStyle(
                includeFontPadding = false
            ),
            lineHeightStyle = LineHeightStyle(
                alignment = LineHeightStyle.Alignment.Bottom,    // <-- IMPORTANT
                trim = LineHeightStyle.Trim.None
            )
        )
    )
)
```