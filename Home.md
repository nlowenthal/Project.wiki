import React, { useState, useEffect } from 'react';
import { nanoid } from 'nanoid';
import PropTypes from 'prop-types';
import classNames from 'classnames';
import isEqual from 'lodash/isEqual';
import memoize from 'lodash/memoize';

import Button from './Button';
import { CHECK_MODEL } from './constants';
import NodeModel from './NodeModel';
import TreeNode from './TreeNode';
import { iconsShape, languageShape, listShape, nodeShape } from './shapes';

interface CheckboxTreeProps {
  nodes: nodeShape[];
  checkModel?: CHECK_MODEL.LEAF | CHECK_MODEL.ALL;
  checked?: listShape;
  direction?: string;
  disabled?: boolean;
  expandDisabled?: boolean;
  expandOnClick?: boolean;
  expanded?: listShape;
  icons?: iconsShape;
  iconsClass?: string;
  id?: string;
  lang?: languageShape;
  name?: string;
  nameAsArray?: boolean;
  nativeCheckboxes?: boolean;
  noCascade?: boolean;
  onlyLeafCheckboxes?: boolean;
  optimisticToggle?: boolean;
  showExpandAll?: boolean;
  showNodeIcon?: boolean;
  showNodeTitle?: boolean;
  onCheck?: (checked: listShape, node: nodeShape) => void;
  onClick?: (node: nodeShape) => void;
  onExpand?: (expanded: listShape, node: nodeShape) => void;
}

const CheckboxTree: React.FC<CheckboxTreeProps> = (props) => {
  const {
    nodes,
    checkModel = CHECK_MODEL.LEAF,
    checked = [],
    direction = 'ltr',
    disabled = false,
    expandDisabled = false,
    expandOnClick = false,
    expanded = [],
    icons: customIcons = {},
    iconsClass = 'fa5',
    id: customId,
    lang = {
      collapseAll: 'Collapse all',
      expandAll: 'Expand all',
      toggle: 'Toggle',
    },
    name,
    nameAsArray = false,
    nativeCheckboxes = false,
    noCascade = false,
    onlyLeafCheckboxes = false,
    optimisticToggle = true,
    showExpandAll = false,
    showNodeIcon = true,
    showNodeTitle = false,
    onCheck = () => {},
    onClick,
    onExpand = () => {},
  } = props;

  const [id] = useState(customId || `rct-${nanoid()}`);
  const [model, setModel] = useState<NodeModel | null>(null);
  const [prevProps, setPrevProps] = useState<CheckboxTreeProps>(props);

  useEffect(() => {
    const newModel = new NodeModel(props);
    newModel.flattenNodes(nodes);
    newModel.deserializeLists({
      checked,
      expanded,
    });
    setModel(newModel);
    setPrevProps(props);
  }, [nodes, checked, expanded]);

  const combineMemorized = memoize((icons1, icons2) => ({ ...icons1, ...icons2 }));

  const onCheckHandler = (nodeInfo) => {
    if (!model) return;
    const newModel = model.clone();
    const node = newModel.getNode(nodeInfo.value);

    newModel.toggleChecked(nodeInfo, nodeInfo.checked, checkModel, noCascade);
    onCheck(newModel.serializeList('checked'), { ...node, ...nodeInfo });
  };

  const onExpandHandler = (nodeInfo) => {
    if (!model) return;
    const newModel = model.clone();
    const node = newModel.getNode(nodeInfo.value);

    newModel.toggleNode(nodeInfo.value, 'expanded', nodeInfo.expanded);
    onExpand(newModel.serializeList('expanded'), { ...node, ...nodeInfo });
  };

  const onNodeClickHandler = (nodeInfo) => {
    if (!model || !onClick) return;
    const node = model.getNode(nodeInfo.value);

    onClick({ ...node, ...nodeInfo });
  };

  const onExpandAll = () => {
    if (!model) return;
    onExpand(
      model
        .clone()
        .expandAllNodes(true)
        .serializeList('expanded')
    );
  };

  const onCollapseAll = () => {
    if (!model) return;
    onExpand(
      model
        .clone()
        .expandAllNodes(false)
        .serializeList('expanded')
    );
  };

  const determineShallowCheckState = (node, noCascade) => {
    if (!model) return 0;
    const flatNode = model.getNode(node.value);

    if (flatNode.isLeaf || noCascade || node.children.length === 0) {
      return flatNode.checked ? 1 : 0;
    }

    if (isEveryChildChecked(node)) {
      return 1;
    }

    if (isSomeChildChecked(node)) {
      return 2;
    }

    return 0;
  };

  const isEveryChildChecked = (node) => {
    if (!model) return false;
    return node.children.every((child) => model.getNode(child.value).checkState === 1);
  };

  const isSomeChildChecked = (node) => {
    if (!model) return false;
    return node.children.some((child) => model.getNode(child.value).checkState > 0);
  };

  const renderTreeNodes = (nodes, parent = {}) => {
    if (!model) return null;

    const { icons: defaultIcons } = CheckboxTree.defaultProps;

    return nodes.map((node) => {
      const key = node.value;
      const flatNode = model.getNode(node.value);
      const children = flatNode.isParent ? renderTreeNodes(node.children, node) : null;

      flatNode.checkState = determineShallowCheckState(node, noCascade);

      const showCheckbox = onlyLeafCheckboxes ? flatNode.isLeaf : flatNode.showCheckbox;
      const parentExpanded = parent.value ? model.getNode(parent.value).expanded : true;

      if (!parentExpanded) {
        return null;
      }

      return (
        <TreeNode
          key={key}
          checked={flatNode.checkState}
          className={node.className}
          disabled={flatNode.disabled}
          expandDisabled={expandDisabled}
          expandOnClick={expandOnClick}
          expanded={flatNode.expanded}
          icon={node.icon}
          icons={combineMemorized(defaultIcons, customIcons)}
          isLeaf={flatNode.isLeaf}
          isParent={flatNode.isParent}
          label={node.label}
          lang={lang}
          optimisticToggle={optimisticToggle}
          showCheckbox={showCheckbox}
          showNodeIcon={showNodeIcon}
          title={showNodeTitle ? node.title || node.label : node.title}
          treeId={id}
          value={node.value}
          onCheck={onCheckHandler}
          onClick={onClick && onNodeClickHandler}
          onExpand={onExpandHandler}
        >
          {children}
        </TreeNode>
      );
    });
  };

  const renderExpandAll = () => {
    const { expandAll, collapseAll } = CheckboxTree.defaultProps.icons;

    if (!showExpandAll) {
      return null;
    }

    return (
      <div className="rct-options">
        <Button
          className="rct-option rct-option-expand-all"
          title={lang.expandAll}
          onClick={onExpandAll}
        >
          {expandAll}
        </Button>
        <Button
          className="rct-option rct-option-collapse-all"
          title={lang.collapseAll}
          onClick={onCollapseAll}
        >
          {collapseAll}
        </Button>
      </div>
    );
  };

  const renderHiddenInput = () => {
    if (!name) {
      return null;
    }

    if (nameAsArray) {
      return renderArrayHiddenInput();
    }

    return renderJoinedHiddenInput();
  };

  const renderArrayHiddenInput = () => {
    return checked.map((value) => {
      const inputName = `${name}[]`;

      return <input key={value} name={inputName} type="hidden" value={value} />;
    });
  };

  const renderJoinedHiddenInput = () => {
    const inputValue = checked.join(',');

    return <input name={name} type="hidden" value={inputValue} />;
  };

  const className = classNames({
    'react-checkbox-tree': true,
    'rct-disabled': disabled,
    [`rct-icons-${iconsClass}`]: true,
    'rct-native-display': nativeCheckboxes,
    'rct-direction-rtl': direction === 'rtl',
  });

  const treeNodes = renderTreeNodes(nodes);

  return (
    <div className={className} id={id}>
      {renderExpandAll()}
      {renderHiddenInput()}
      {treeNodes}
    </div>
  );
};

CheckboxTree.propTypes = {
  nodes: PropTypes.arrayOf(nodeShape).isRequired,
  checkModel: PropTypes.oneOf([CHECK_MODEL.LEAF, CHECK_MODEL.ALL]),
  checked: listShape,
  direction: PropTypes.string,
  disabled: PropTypes.bool,
  expandDisabled: PropTypes.bool,
  expandOnClick: PropTypes.bool,
  expanded: listShape,
  icons: iconsShape,
  iconsClass: PropTypes.string,
  id: PropTypes.string,
  lang: languageShape,
  name: PropTypes.string,
  nameAsArray: PropTypes.bool,
  nativeCheckboxes: PropTypes.bool,
  noCascade: PropTypes.bool,
  onlyLeafCheckboxes: PropTypes.bool,
  optimisticToggle: PropTypes.bool,
  showExpandAll: PropTypes.bool,
  showNodeIcon: PropTypes.bool,
  showNodeTitle: PropTypes.bool,
  onCheck: PropTypes.func,
  onClick: PropTypes.func,
  onExpand: PropTypes.func,
};

export default CheckboxTree;
