const $ = (sel, ctx = document) => ctx.querySelector(sel);
const $$ = (sel, ctx = document) => Array.from(ctx.querySelectorAll(sel));

const storage = {
	get(key, fallback) {
		try {
			const raw = localStorage.getItem(key);
			return raw ? JSON.parse(raw) : fallback;
		} catch (e) { return fallback; }
	},
	set(key, value) {
		localStorage.setItem(key, JSON.stringify(value));
	}
};

function replaceIcons(scope) {
	try {
		if (typeof feather !== 'undefined' && feather && typeof feather.replace === 'function') {
			if (scope) {
				feather.replace({ element: scope });
			} else {
				feather.replace();
			}
		}
	} catch (_) { /* no-op if icons unavailable */ }
}

const uid = () => Math.random().toString(36).slice(2, 10) + Date.now().toString(36).slice(-4);

const state = {
	tasks: storage.get('zentasks:tasks', []),
	filter: 'all',
	sort: storage.get('zentasks:sort', 'created_desc'),
	query: '',
	theme: storage.get('zentasks:theme', 'dark')
};

const elements = {
	list: $('#list'),
	empty: $('#empty'),
	countAll: $('#count-all'),
	countActive: $('#count-active'),
	countDone: $('#count-done'),
	addBtn: $('#add-btn'),
	newText: $('#new-text'),
	newDue: $('#new-due'),
	newPriority: $('#new-priority'),
	newTags: $('#new-tags'),
	filters: $$('.tab'),
	tabs: $('.tabs'),
	search: $('#search'),
	sort: $('#sort'),
	clearCompleted: $('#clear-completed'),
	exportBtn: $('#export-json'),
	importBtn: $('#import-json'),
	importFile: $('#import-file'),
	themeToggle: $('#theme-toggle')
};

function save() {
	storage.set('zentasks:tasks', state.tasks);
	storage.set('zentasks:sort', state.sort);
	storage.set('zentasks:theme', state.theme);
}

function setTheme(theme) {
	state.theme = theme;
	document.documentElement.setAttribute('data-theme', theme === 'light' ? 'light' : 'dark');
	elements.themeToggle.innerHTML = '';
	const icon = document.createElement('i');
	icon.setAttribute('data-feather', theme === 'light' ? 'moon' : 'sun');
	elements.themeToggle.appendChild(icon);
	replaceIcons();
	save();
}

function addTask(text, { dueDate = '', priority = 'normal', tags = [] } = {}) {
	const task = {
		id: uid(),
		text: text.trim(),
		createdAt: Date.now(),
		completed: false,
		dueDate: dueDate || '',
		priority,
		tags
	};
	state.tasks.unshift(task);
	save();
	render();
}

function updateTask(id, partial) {
	const i = state.tasks.findIndex(t => t.id === id);
	if (i === -1) return;
	state.tasks[i] = { ...state.tasks[i], ...partial };
	save();
	render();
}

function deleteTask(id) {
	state.tasks = state.tasks.filter(t => t.id !== id);
	save();
	render();
}

function clearCompleted() {
	state.tasks = state.tasks.filter(t => !t.completed);
	save();
	render();
}

function parseTags(str) {
	return str
		.split(',')
		.map(s => s.trim())
		.filter(Boolean)
		.map(s => s.startsWith('#') ? s.slice(1) : s);
}

function parseQuery(query) {
	const q = query.trim();
	const tagMatches = q.match(/(?:#|tag:)([^\s#]+)/g) || [];
	const tags = tagMatches.map(m => m.replace(/^(#|tag:)/, ''));
	const text = q.replace(/(?:#|tag:)[^\s#]+/g, '').trim();
	return { text, tags };
}

function matchesQuery(task, query) {
	const { text, tags } = parseQuery(query);
	const textOk = !text || task.text.toLowerCase().includes(text.toLowerCase());
	const tagsOk = tags.length === 0 || tags.every(tag => task.tags.includes(tag));
	return textOk && tagsOk;
}

function sortTasks(tasks, mode) {
	switch (mode) {
		case 'created_asc': return tasks.slice().sort((a,b) => a.createdAt - b.createdAt);
		case 'created_desc': return tasks.slice().sort((a,b) => b.createdAt - a.createdAt);
		case 'due_asc': return tasks.slice().sort((a,b) => (a.dueDate || '9999-12-31').localeCompare(b.dueDate || '9999-12-31'));
		case 'due_desc': return tasks.slice().sort((a,b) => (b.dueDate || '0000-01-01').localeCompare(a.dueDate || '0000-01-01'));
		case 'priority_desc': {
			const order = { high: 2, normal: 1, low: 0 };
			return tasks.slice().sort((a,b) => order[b.priority] - order[a.priority]);
		}
		case 'priority_asc': {
			const order = { high: 2, normal: 1, low: 0 };
			return tasks.slice().sort((a,b) => order[a.priority] - order[b.priority]);
		}
		default: return tasks;
	}
}

function computeStats(tasks) {
	const total = tasks.length;
	const done = tasks.filter(t => t.completed).length;
	const active = total - done;
	return { total, done, active };
}

function createTaskElement(task) {
	const li = document.createElement('li');
	li.className = 'todo';
	li.draggable = true;
	li.dataset.id = task.id;
	if (task.completed) li.classList.add('completed');

	li.innerHTML = `
		<div class="todo__handle" title="Drag to reorder" aria-label="Drag handle"><i data-feather="grid"></i></div>
		<div class="todo__check"><input class="checkbox" type="checkbox" ${task.completed ? 'checked' : ''} aria-label="Mark complete" /></div>
		<div class="todo__title" contenteditable="true" spellcheck="false"></div>
		<div class="todo__meta">
			<span class="todo__pill todo__priority ${task.priority === 'high' ? 'todo__priority--high' : task.priority === 'low' ? 'todo__priority--low' : ''}">${task.priority}</span>
			<span class="todo__pill todo__due ${isOverdue(task) ? 'todo__due--overdue' : ''}">${task.dueDate || 'No due'}</span>
		</div>
		<div class="todo__tags"></div>
	`;

	li.querySelector('.todo__title').textContent = task.text;
	const tagsWrap = li.querySelector('.todo__tags');
	task.tags.forEach(tag => {
		const s = document.createElement('span');
		s.className = 'todo__pill';
		s.textContent = `#${tag}`;
		tagsWrap.appendChild(s);
	});

	feather.replace({ element: li });

	// Events
	li.querySelector('.checkbox').addEventListener('change', (e) => {
		updateTask(task.id, { completed: e.target.checked });
	});

	const titleEl = li.querySelector('.todo__title');
	titleEl.addEventListener('keydown', (e) => {
		if (e.key === 'Enter') { e.preventDefault(); titleEl.blur(); }
	});
	titleEl.addEventListener('blur', () => {
		const newText = titleEl.textContent.trim();
		if (!newText) { titleEl.textContent = task.text; return; }
		if (newText !== task.text) updateTask(task.id, { text: newText });
	});

	// Drag and drop
	li.addEventListener('dragstart', (e) => {
		li.classList.add('dragging');
		e.dataTransfer.effectAllowed = 'move';
	});
	li.addEventListener('dragend', () => { li.classList.remove('dragging'); });

	return li;
}

function isOverdue(task) {
	if (!task.dueDate || task.completed) return false;
	const today = new Date();
	const due = new Date(task.dueDate + 'T23:59:59');
	return due < today;
}

function render() {
	// Filter (always all now) + search
	let tasks = state.tasks.filter(t => matchesQuery(t, state.query));
	// Sort
	tasks = sortTasks(tasks, state.sort);
	// Render list
	elements.list.innerHTML = '';
	if (tasks.length === 0) {
		elements.empty.hidden = false;
	} else {
		elements.empty.hidden = true;
		tasks.forEach(task => {
			const el = createTaskElement(task);
			elements.list.appendChild(el);
		});
	}
	// Stats
	const stats = computeStats(state.tasks);
	elements.countAll.textContent = String(stats.total);
	elements.countActive.textContent = String(stats.active);
	elements.countDone.textContent = String(stats.done);
	// Icons
	replaceIcons();
}

function handleAddFromInputs() {
	const text = elements.newText.value.trim();
	if (!text) return;
	const dueDate = elements.newDue.value;
	const priority = elements.newPriority.value;
	const tags = parseTags(elements.newTags.value);
	addTask(text, { dueDate, priority, tags });
	elements.newText.value = '';
	elements.newTags.value = '';
}

function setupComposer() {
	elements.addBtn.addEventListener('click', handleAddFromInputs);
	elements.newText.addEventListener('keydown', (e) => {
		if (e.key === 'Enter') handleAddFromInputs();
	});
}

function setupFilters() {
	// No-op: only "All" tab remains
}

function setupSearchSort() {
	elements.search.addEventListener('input', () => {
		state.query = elements.search.value;
		render();
	});
	elements.sort.value = state.sort;
	elements.sort.addEventListener('change', () => {
		state.sort = elements.sort.value;
		save();
		render();
	});
}

function setupClearExportImport() {
	elements.clearCompleted.addEventListener('click', clearCompleted);
	elements.exportBtn.addEventListener('click', () => {
		const data = { tasks: state.tasks };
		const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' });
		const url = URL.createObjectURL(blob);
		const a = document.createElement('a');
		a.href = url;
		a.download = `zentasks-${new Date().toISOString().slice(0,10)}.json`;
		a.click();
		URL.revokeObjectURL(url);
	});
	elements.importBtn.addEventListener('click', () => elements.importFile.click());
	elements.importFile.addEventListener('change', async () => {
		const file = elements.importFile.files[0];
		if (!file) return;
		try {
			const text = await file.text();
			const data = JSON.parse(text);
			if (Array.isArray(data.tasks)) {
				state.tasks = data.tasks.map(t => ({
					id: t.id || uid(),
					text: String(t.text || '').trim(),
					createdAt: t.createdAt || Date.now(),
					completed: Boolean(t.completed),
					dueDate: t.dueDate || '',
					priority: ['low','normal','high'].includes(t.priority) ? t.priority : 'normal',
					tags: Array.isArray(t.tags) ? t.tags.map(String) : []
				})).filter(t => t.text);
				save();
				render();
			}
		} catch (e) {
			alert('Invalid JSON file');
		}
		elements.importFile.value = '';
	});
}

function setupDragAndDrop() {
	elements.list.addEventListener('dragover', (e) => {
		e.preventDefault();
		const after = getDragAfterElement(elements.list, e.clientY);
		const dragging = $('.todo.dragging');
		if (!dragging) return;
		if (after == null) {
			elements.list.appendChild(dragging);
		} else {
			elements.list.insertBefore(dragging, after);
		}
	});
	elements.list.addEventListener('drop', () => {
		const ids = $$('.todo', elements.list).map(el => el.dataset.id);
		const newOrder = ids.map(id => state.tasks.find(t => t.id === id)).filter(Boolean);
		state.tasks = newOrder;
		save();
		render();
	});
}

function getDragAfterElement(container, y) {
	const els = [...container.querySelectorAll('.todo:not(.dragging)')];
	return els.reduce((closest, child) => {
		const box = child.getBoundingClientRect();
		const offset = y - box.top - box.height / 2;
		if (offset < 0 && offset > closest.offset) {
			return { offset, element: child };
		} else {
			return closest;
		}
	}, { offset: Number.NEGATIVE_INFINITY }).element;
}

function setupTheme() {
	const prefersLight = window.matchMedia && window.matchMedia('(prefers-color-scheme: light)').matches;
	const initial = state.theme || (prefersLight ? 'light' : 'dark');
	setTheme(initial);
	elements.themeToggle.addEventListener('click', () => setTheme(state.theme === 'light' ? 'dark' : 'light'));
}

function bootstrapIcons() {
	replaceIcons();
}

function main() {
	setupTheme();
	setupComposer();
	setupFilters();
	setupSearchSort();
	setupClearExportImport();
	setupDragAndDrop();
	bootstrapIcons();
	render();
}

document.addEventListener('DOMContentLoaded', main); 