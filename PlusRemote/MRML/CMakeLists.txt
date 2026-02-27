project(vtkSlicer${MODULE_NAME}ModuleMRML)

set(KIT ${PROJECT_NAME})

set(${KIT}_EXPORT_DIRECTIVE "VTK_SLICER_${MODULE_NAME_UPPER}_MODULE_MRML_EXPORT")

set(${KIT}_INCLUDE_DIRECTORIES
  ${vtkSlicerOpenIGTLinkIFModuleMRML_INCLUDE_DIRS}
  ${Slicer_Base_INCLUDE_DIRS}
  ${vtkSlicerAnnotationsModuleMRML_INCLUDE_DIRS}
  ${vtkSlicerMarkupsModuleMRML_INCLUDE_DIRS}
  )

set(${KIT}_SRCS
  vtkMRMLPlusRemoteNode.cxx
  vtkMRMLPlusRemoteNode.h
  vtkMRMLPlusServerNode.cxx
  vtkMRMLPlusServerNode.h
  vtkMRMLPlusServerLauncherNode.cxx
  vtkMRMLPlusServerLauncherNode.h
  vtkSlicerPlusOpenIGTLinkCommand.cxx
  vtkSlicerPlusOpenIGTLinkCommand.h
  )

set(${KIT}_TARGET_LIBRARIES
  vtkSlicerOpenIGTLinkIFModuleMRML
  )

link_directories(${Slicer_Base_LIBRARY_DIRS}
  ${Slicer_Libs_LIBRARY_DIRS}
  ${EXTRA_MODULE_LIB_DIRS}
  ${vtkAddon_LIB_DIR}
)

# --------------------------------------------------------------------------
SlicerMacroBuildModuleMRML(
  NAME ${KIT}
  EXPORT_DIRECTIVE ${${KIT}_EXPORT_DIRECTIVE}
  INCLUDE_DIRECTORIES ${${KIT}_INCLUDE_DIRECTORIES}
  SRCS ${${KIT}_SRCS}
  TARGET_LIBRARIES ${${KIT}_TARGET_LIBRARIES}
  )
