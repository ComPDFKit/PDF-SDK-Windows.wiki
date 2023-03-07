`string resPath = "***";`
<br/>
`string inputFilePath = "***";`
<br/>
`string outputFolderPath = "***";`
<br/>
`string outputFileName = "***";`
<br/>
`OnProgress getPageIndex = null;`
<br/>
<br/>
`CPDFConverter.Init(resPath);`
<br/>
`CPDFConverterWord converter = new CPDFConverterWord(inputFilePath);`
<br/>
<br/>
`int pageCount = converter.GetPagesCount();`
<br/>
`int[] pageArray = new int[pageCount];`
<br/>
`for (int i = 0; i < pageArray.Length; i++)`
<br/>
`{`
<br/>
    `pageArray[i] = i + 1;`
<br/>
`}`
<br/>
<br/>
`getPageIndex += GetPageIndex;`
<br/>
`CPDFConvertWordOptions options = new CPDFConvertWordOptions();`
<br/>
`converter.Convert(outputFolderPath, outputFileName, options, pageArray, getPageIndex);`
<br/>