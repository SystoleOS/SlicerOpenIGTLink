project(vtkSlicer${MODULE_NAME}ModuleLogic)

set(KIT ${PROJECT_NAME})

set(${KIT}_EXPORT_DIRECTIVE "VTK_SLICER_${MODULE_NAME_UPPER}_MODULE_LOGIC_EXPORT")

set(${KIT}_INCLUDE_DIRECTORIES ${vtkSlicerOpenIGTLinkIFModuleLogic_INCLUDE_DIRS})

set(${KIT}_SRCS
  vtkSlicerOpenIGTLinkRemoteLogic.cxx
  vtkSlicerOpenIGTLinkRemoteLogic.h
  )

LIST(APPEND ${KIT}_TARGET_LIBRARIES
  ${ITK_LIBRARIES}
  vtkSlicer${MODULE_NAME}ModuleMRML
  vtkSlicerOpenIGTLinkIFModuleLogic
  )

link_directories(${Slicer_Base_LIBRARY_DIRS}
  ${Slicer_Libs_LIBRARY_DIRS}
   ${EXTRA_MODULE_LIB_DIRS}
  ${vtkAddon_LIB_DIR}
)

#-----------------------------------------------------------------------------
SlicerMacroBuildModuleLogic(
  NAME ${KIT}
  EXPORT_DIRECTIVE ${${KIT}_EXPORT_DIRECTIVE}
  INCLUDE_DIRECTORIES ${${KIT}_INCLUDE_DIRECTORIES}
  SRCS ${${KIT}_SRCS}
  TARGET_LIBRARIES ${${KIT}_TARGET_LIBRARIES}
  ${DISABLE_WRAP_PYTHON}
  )
