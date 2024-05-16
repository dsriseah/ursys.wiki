URSYS WebApps try to keep data- and app-level operations code out of the user interface, so our code can be run without an GUI or be easily adapted to other GUI frameworks. Here's an example of how a **React root component** interfaces with URSYS lifecycle and appcore modules.

>[!NOTE]
> The following pseudocode is based on GEMSTEP's Script Editing Wizard prototype, and uses an earlier version of URSYS conventions

#### pseudocode - class component
_boilerplate stuff removed for clarity_
``` ts
/** IMPORT LIBRARIES **/

import React from 'react';
import UR from '@gemstep/ursys/client';
import * as WIZCORE from 'modules/appcore/ac-wizcore';
import * as DC_PROJECTS from 'modules/datacore/dc-projects';
import { ButtonConsole } from './wiz/edit/ButtonConsole';

/** LIFECYCLE HOOKS **/

UR.HookPhase('UR/LOAD_ASSETS', () => {
  return DC_PROJECTS(`/assets/projectname`);
});

/** REACT ROOT **/

class DevWizard extends React.Component {
  constructor() {
    this.state = WIZCORE.State();
    this.handleWizUpdate = this.handleWizUpdate.bind(this);
    this.handleSlotUpdate = this.handleSlotUpdate.bind(this);
  }

  componentDidMount() {
      UR.SystemAppConfig({ autoRun: true }); // initialize renderer
      document.addEventListener('click', WIZCORE.DispatchClick);
      WIZCORE.SubscribeState(this.handleWizUpdate);
  }

  componentWillUnmount() {
    WIZCORE.UnsubscribeState(this.handleWizUpdate);
  }

  /** INCOMING: handle WIZCORE event updates **/

  handleWizUpdate(vmStateEvent) {
    this.setState(vmStateEvent);
  }

  render() {
    const { sel_linenum, sel_linepos, script_page } = this.state;
    return (
      <div id="gui-wizard">
        <ScriptViewWiz_Block script_page={script_page} sel_linenum={sel_linenum} />
        <ButtonConsole />
      </div>
    );
  }
}

/** EXPORT COMPONENT **/
export default DevWizard;
```

## Lifecycle Notes