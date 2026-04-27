<template>
  <div class="py-4">
    <div class="d-flex gap-2 mb-4 overflow-auto pb-2">
      <select class="form-select w-auto"><option>Genre</option></select>
      <select class="form-select w-auto"><option>Country</option></select>
      <button v-for="btn in ['NAME', 'YEAR', 'RATING', '||', 'RESET']" :key="btn" class="btn btn-dark btn-sm">
        {{ btn }}
      </button>
    </div>

    <div class="row g-4 mb-5">
      <div class="col-12 col-md-4" v-for="n in 6" :key="n">
        <div class="card h-100 border-dark">
          <div class="bg-light border-bottom d-flex justify-content-center align-items-center" style="height: 180px">
            <div class="rounded-circle bg-secondary-subtle p-4"></div>
          </div>
          <div class="card-body">
            <h5 class="fw-bold mb-1">Title film</h5>
            <small class="d-block text-muted mb-2">Rating</small>
            <small class="d-block text-muted mb-2">Duration</small>
            <p class="small text-secondary mb-3">Genres</p>
            <button class="btn btn-dark btn-sm px-4">VIEW</button>
          </div>
        </div>
      </div>
        <div class="d-flex justify-content-center gap-2 mt-4">
        <button v-for="p in 5" :key="p" 
        class="btn btn-dark justify-content-center" 
        style="width: 40px; height: 40px; border-radius: 10px;">
        {{ p }}
      </button>
    </div>
    </div>
  </div>
</template>