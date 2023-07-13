welcome

import React, { useState, ChangeEvent } from 'react';
import CheckboxTree from 'react-checkbox-tree';

import { fileSystem as nodes } from './common';

const FilterExample: React.FC = () => {
  const [checked, setChecked] = useState<string[]>([
    '/app/Http/Controllers/WelcomeController.js',
    '/app/Http/routes.js',
    '/public/assets/style.css',
    '/public/index.html',
    '/.gitignore',
  ]);
  const [expanded, setExpanded] = useState<string[]>(['/app']);
  const [filterText, setFilterText] = useState('');
  const [filteredNodes, setFilteredNodes] = useState<any[]>(nodes);

  const onCheck = (checked: string[]) => {
    setChecked(checked);
  };

  const onExpand = (expanded: string[]) => {
    setExpanded(expanded);
  };

  const onFilterChange = (e: ChangeEvent<HTMLInputElement>) => {
    setFilterText(e.target.value);
    filterTree(e.target.value);
  };

  const filterTree = (filterText: string) => {
    // Reset nodes back to unfiltered state
    if (!filterText) {
      setFilteredNodes(nodes);
      return;
    }

    setFilteredNodes(nodes.reduce(filterNodes, []));
  };

  const filterNodes = (filtered: any[], node: any) => {
    const children = (node.children || []).reduce(filterNodes, []);

    if (
      // Node's label matches the search string
      node.label.toLocaleLowerCase().indexOf(filterText.toLocaleLowerCase()) > -1 ||
      // Or a children has a matching node
      children.length
    ) {
      filtered.push({ ...node, children });
    }

    return filtered;
  };

  return (
    <div className="filter-container">
      <input
        className="filter-text"
        placeholder="Search..."
        type="text"
        value={filterText}
        onChange={onFilterChange}
      />
      <CheckboxTree
        checked={checked}
        expanded={expanded}
        nodes={filteredNodes}
        onCheck={onCheck}
        onExpand={onExpand}
      />
    </div>
  );
};

export default FilterExample;
