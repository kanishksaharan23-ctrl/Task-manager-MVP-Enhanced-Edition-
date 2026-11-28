# Task-manager-MVP-Enhanced-Edition-
//my code .js
}

         const prioColors = {
          HIGH: 'var(--rose)',
          MEDIUM: 'var(--amber)',
          LOW: 'var(--emerald)'
        };

        tasks.forEach(t => {
          const prioColor = prioColors[t.priority] || 'var(--emerald)';
          const dueStr = t.due_date
            ? new Date(t.due_date).toLocaleDateString('en-IN', { month: 'short', day: 'numeric' })
            : 'No deadline';

          const card = document.createElement('div');
          card.className = 'kanban-card-item';
          card.draggable = true;
          card.dataset.taskId = t.task_id;
          card.innerHTML = `
            <div class="kanban-card-title">${t.title}</div>
            <div class="kanban-card-meta">
              <span style="background:${prioColor}20; color:${prioColor}; font-size:10px; font-weight:700; padding:2px 7px; border-radius:999px;">${t.priority}</span>
              <span style="font-size:11px; color:var(--text-dim); margin-left:auto;">📅 ${dueStr}</span>
            </div>`;

          card.addEventListener('dragstart', e => {
            draggedTaskId = t.task_id;
            card.classList.add('dragging');
            e.dataTransfer.effectAllowed = 'move';
          });
          card.addEventListener('dragend', () => card.classList.remove('dragging'));
          container.appendChild(card);
        });
      });
    }

    async function dropKanbanCard(event, newStatus) {
      event.preventDefault();
      event.currentTarget.classList.remove('drag-over');
      if (!draggedTaskId) return;

      const statusLabels = {
        PENDING: 'To Do',
        ACCEPTED: 'In Progress',
        REVIEW: 'Under Review',
        COMPLETED: 'Completed'
      };
      showToast(`Moving task to ${statusLabels[newStatus]}...`);

      try {
        await fetch(`${API_BASE}/tasks/${draggedTaskId}`, {
          method: 'PUT',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ status: newStatus })
        });
      } catch (e) {
        const local = localTasks?.find(t => t.task_id === draggedTaskId);
        if (local) local.status = newStatus;
      }

      draggedTaskId = null;
      renderKanban();
      if (newStatus === 'COMPLETED') playSpecialSound('victory');
    }

    // Assignment Tracker
    async function renderAssignments() {
      const tbody = document.getElementById('assign-tracker-tbody');
      if (!tbody) return;

      const search = (document.getElementById('assign-search')?.value || '').toLowerCase();
      const statusF = document.getElementById('assign-status-filter')?.value || 'ALL';
      const allTasks = await getAllTasksLocal();

      const academicTasks = allTasks.filter(t => {
        const matchSearch = !search || t.title.toLowerCase().includes(search) || (t.subject || '').toLowerCase().includes(search);
        const matchStatus = statusF === 'ALL' || (t.submission_status || 'Drafting') === statusF;
        return matchSearch && matchStatus;
      });

      if (academicTasks.length === 0) {
        tbody.innerHTML = '<tr><td colspan="6" style="text-align:center; padding:40px; color:var(--text-dim);">No assignments match. Create tasks with Academic category.</td></tr>';
        return;
      }

      const statusStyles = {
        Graded: 'status-graded',
        Submitted: 'status-submitted'
      };

      tbody.innerHTML = academicTasks.map(t => {
        const subStatus = t.submission_status || 'Drafting';
        const statusColor = statusStyles[subStatus] || 'status-drafting';
        const dueStr = t.due_date
          ? new Date(t.due_date).toLocaleDateString('en-IN', { day: '2-digit', month: 'short', year: 'numeric' })
          : '—';
        const isOverdue = t.due_date && new Date(t.due_date) < new Date() && t.status !== 'COMPLETED';

        return `<tr>
          <td style="font-weight:700; color:var(--text-main);">${t.subject || t.category || 'Academic'}</td>
          <td style="color:var(--text-main);">${t.title}</td>
          <td style="color:${isOverdue ? 'var(--rose)' : 'var(--text-muted)'}; font-weight:${isOverdue ? '700' : '500'};">${dueStr}${isOverdue ? ' ⚠️' : ''}</td>
          <td><span class="status-chip ${statusColor}">${subStatus}</span></td>
          <td style="color:var(--emerald); font-weight:700;">${t.marks || '—'}</td>
          <td>
            <button onclick="markTaskDone('${t.task_id}')" style="background:var(--primary-light); border:1px solid var(--primary); color:var(--primary); border-radius:var(--radius-sm); padding:3px 8px; font-size:11px; font-weight:700; cursor:pointer;">Mark Done</button>
          </td>
        </tr>`;
      }).join('');
    }

    // Undo Delete
    let lastDeletedTask = null;
    let undoTimeout = null;

    function undoDelete() {
      if (!lastDeletedTask) return;
      localTasks = localTasks || [];
      localTasks.unshift(lastDeletedTask);
      lastDeletedTask = null;
      clearTimeout(undoTimeout);
      showToast('Task restored!');
      loadTasks();
    }

    // Keyboard Shortcuts
    document.addEventListener('keydown', e => {
      if (['INPUT', 'TEXTAREA', 'SELECT'].includes(e.target.tagName)) return;

      switch (e.key.toLowerCase()) {
        case 'n': openPostTaskModal(); break;
        case 'm': switchTab('myday'); break;
        case 'k': switchTab('kanban'); break;
        case 'f':
          if (typeof openFocusMode === 'function') openFocusMode();
          break;
        case 'escape':
          document.querySelectorAll('.modal-overlay, #focus-workspace-modal, #theme-modal')
            .forEach(m => m.style.display = 'none');
          break;
      }
    });
  </script>

  <button class="fab-quick-add" onclick="openPostTaskModal()" title="Quick Add Task (Shortcut: N)">+</button>
</body>
</html>
