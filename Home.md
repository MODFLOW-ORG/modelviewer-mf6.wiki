## Welcome to the modelviewer-mf6 wiki!

### Tentative development plans in order of priority (2022-04-20):

* Update VTK

    :heavy_check_mark: VTK 9.1 implemented

    - Created Jupyter Notebooks to verify and validate VTK libraries/dlls
    - CMakeLists.txt and CMakePresets.json updated to build either vtk-6.1 or vtk-9.1
    - Added preprocessor directives to handle differences between VTK versions (`VTK_MAJOR_VERSION`, `VTK_MINOR_VERSION`)
    - Added preprocessor definition (`MV_USE_VTKMFCWINDOW`) to use `vtkMFCWindow` class
    - Reimplemented 'Export As Bmp...', 'Export Animation...', and 'Copy Display To Clipboard'
    - Fixed [MODFLOW-USGS/modelview-mf6#48](https://github.com/MODFLOW-USGS/modelviewer-mf6/issues/48)

* Convert to Qt

    :black_square_button: Needs additional testing

* Fix bugs related to CSUB ([#20](https://github.com/MODFLOW-USGS/modelviewer-mf6/issues/20)/[#31](https://github.com/MODFLOW-USGS/modelviewer-mf6/pull/31))

    :grey_question: Still need feedback

* Add ability to load concentration files (prudic2004)

    :heavy_check_mark: partially implemented -- binary head or concentration files can now be loaded
    
     - Now saves relative file paths in the (*.mvmf6) file

* lgr two flow models

    :grey_question: Still need feedback

* modpath

    :grey_question: Still need feedback

* Installer

    :grey_question: Lowest priority