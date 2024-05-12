# 1.ACCORDION

```jsx
import React, { useState } from "react";
import data from "./data";

const Accordion = () => {
  const [selected, setSelected] = useState(null);

  const handleClick = (id) => {
    setSelected(selected === id ? null : id);
  };

  return (
    <div>
      <h2>Accordion</h2>
      <div className="wrapper">
        {data.map((item) => (
          <div key={item.id} className="bg-gray-500 text-white rounded m-4">
            <div
              className="flex justify-between items-center p-2 cursor-pointer"
              onClick={() => handleClick(item.id)}
            >
              <h2 className="text-3xl">{item.title}</h2>
              <span>+</span>
            </div>
            {item.id === selected && <p className="p-5">{item.content}</p>}
          </div>
        ))}
      </div>
    </div>
  );
};

export default Accordion;


```
# 2. ACCORDION - MULTI SELECTION

```jsx

import React, { useState } from "react";
import data from "./data";

const Accordion = () => {
  const [selected, setSelected] = useState(null);
  const [multiSelection, setMultiSelection] = useState(false);
  const [multi, setMulti] = useState([]);

  const handleSelectionClick = (id) => {
    if (multiSelection) {
      const index = multi.indexOf(id);
      if (index === -1) {
        const updatedMulti = [...multi, id];
        setMulti(updatedMulti);
      } else {
        const updatedMulti = [...multi];
        updatedMulti.splice(index, 1);
        setMulti(updatedMulti);
      }
    } else {
      setSelected(selected === id ? null : id);
    }
  };

  return (
    <div>
      <h2>Accordion</h2>
      <button onClick={() => setMultiSelection(!multiSelection)}>
        {multiSelection ? "Enable Single Selection" : "Enable Multi Selection"}
      </button>
      <div className="wrapper">
        {data.map((item) => (
          <div key={item.id} className="bg-gray-500 text-white rounded m-4">
            <div
              className="flex justify-between items-center p-2 cursor-pointer"
              onClick={() => handleSelectionClick(item.id)}
            >
              <h2 className="text-3xl">{item.title}</h2>
              <span>+</span>
            </div>
            {(multiSelection && multi.includes(item.id)) || item.id === selected ? (
              <p className="p-5">{item.content}</p>
            ) : null}
          </div>
        ))}
      </div>
    </div>
  );
};

export default Accordion;



```