project(qSlicer${MODULE_NAME}ModuleWidgets)

set(KIT ${PROJECT_NAME})

set(${KIT}_EXPORT_DIRECTIVE "Q_SLICER_MODULE_${MODULE_NAME_UPPER}_WIDGETS_EXPORT")

set(${KIT}_INCLUDE_DIRECTORIES
  ${vtkSlicerOpenIGTLinkIFModuleMRML_INCLUDE_DIRS}
  ${vtkSlicer${MODULE_NAME}ModuleMRML_INCLUDE_DIRS}
  )

set(${KIT}_SRCS
  qMRMLPlusServerLauncherRemoteWidget.cxx
  qMRMLPlusServerLauncherRemoteWidget.h
  qMRMLPlusServerLauncherTableView.cxx
  qMRMLPlusServerLauncherTableView.h
  )

set(${KIT}_MOC_SRCS
  qMRMLPlusServerLauncherRemoteWidget.h
  qMRMLPlusServerLauncherTableView.h
  )

set(${KIT}_UI_SRCS
  Resources/UI/qMRMLPlusServerLauncherRemoteWidget.ui
  Resources/UI/qMRMLPlusServerLauncherTableView.ui
  )

set(${KIT}_RESOURCES
  Resources/qMRMLPlusServerLauncherRemoteWidget.qrc
  )

set(${KIT}_TARGET_LIBRARIES
  vtkSlicerOpenIGTLinkIFModuleMRML
  vtkSlicer${MODULE_NAME}ModuleMRML
  vtkSlicer${MODULE_NAME}ModuleLogic
  qMRMLWidgets
  )


link_directories(${Slicer_Base_LIBRARY_DIRS}
  ${Slicer_Libs_LIBRARY_DIRS}
  ${EXTRA_MODULE_LIB_DIRS}
  ${vtkAddon_LIB_DIR}
)

#-----------------------------------------------------------------------------
SlicerMacroBuildModuleWidgets(
  NAME ${KIT}
  EXPORT_DIRECTIVE ${${KIT}_EXPORT_DIRECTIVE}
  INCLUDE_DIRECTORIES ${${KIT}_INCLUDE_DIRECTORIES}
  SRCS ${${KIT}_SRCS}
  MOC_SRCS ${${KIT}_MOC_SRCS}
  UI_SRCS ${${KIT}_UI_SRCS}
  TARGET_LIBRARIES ${${KIT}_TARGET_LIBRARIES}
  RESOURCES ${${KIT}_RESOURCES}
  WRAP_PYTHONQT
  )

#-----------------------------------------------------------------------------
add_subdirectory(DesignerPlugins)
